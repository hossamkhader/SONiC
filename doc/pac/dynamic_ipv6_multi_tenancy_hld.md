# Dynamic IPv6 Multi-tenancy for Port Access Control

## Table of Contents

- [1. Revision](#1-revision)
- [2. Scope](#2-scope)
- [3. Definitions/Abbreviations](#3-definitionsabbreviations)
- [4. Overview](#4-overview)
- [5. Requirements](#5-requirements)
- [6. Architecture Design](#6-architecture-design)
- [7. High-Level Design](#7-high-level-design)
- [8. SAI API](#8-sai-api)
- [9. Configuration and management](#9-configuration-and-management)
- [10. Warmboot and Fastboot Design Impact](#10-warmboot-and-fastboot-design-impact)
- [11. Memory Consumption](#11-memory-consumption)
- [12. Restrictions/Limitations](#12-restrictionslimitations)
- [13. Testing Requirements/Design](#13-testing-requirementsdesign)
- [14. Open/Action items](#14-openaction-items)

## 1. Revision

| Rev | Date | Author | Change Description |
| --- | --- | --- | --- |
| 0.1 | 2026-12-06 | Hossam Khader | Initial version |

## 2. Scope

This document describes an extension to SONiC Port Access Control (PAC) that
gives each tenant authenticated with 802.1X its own IPv6 subnet on the port,
isolates tenants from each other with dynamic ACLs, and advertises aggregated
tenant prefixes through BGP. It builds on the PAC design in
[Port Access Control](Port%20Access%20Control.md); authentication, MAB, VLAN
assignment and the existing PAC session handling are unchanged.

## 3. Definitions/Abbreviations

| Term | Meaning |
| --- | --- |
| PAC | Port Access Control: SONiC's 802.1X/MAB port authentication feature (`pacd`, `hostapd`, `hostapdmgrd`). |
| authmgr | The authentication manager inside `pacd` that owns client sessions. |
| Tenant | A group of clients that may reach each other, identified by the tenant ID in the RADIUS reply. |
| Tenant port | A port with an IPv6 profile bound to it. |
| IPv6 profile | A named set of bit-field properties that builds a tenant's IPv6 subnet. |
| VSA | RADIUS Vendor-Specific Attribute. |
| RA | ICMPv6 Router Advertisement. |
| SLAAC | IPv6 Stateless Address Autoconfiguration. |
| ND | IPv6 Neighbor Discovery. |

## 4. Overview

In a multi-tenant fabric, hosts of different tenants attach to the same
switches. Today PAC can only place an authenticated client in a VLAN, so
separating tenants means a VLAN (and usually a VRF) per tenant on every switch.

This feature lets the RADIUS server name the client's tenant instead. The
switch then:

1. turns the port into a routed port and gives it a `/64` built from a
   configured profile, the tenant ID and the port, and sends router
   advertisements so hosts configure their addresses with SLAAC;
2. binds ingress and egress ACLs to the port that let a tenant's hosts reach
   only addresses of the same tenant;
3. advertises one summary route per tenant prefix into BGP.

All of this is removed when the tenant's last session on the port ends, and
the port goes back to being an L2 access port.

## 5. Requirements

### 5.1 Functional requirements

- Use the existing 802.1X authenticator and RADIUS exchange.
- Take the tenant ID from the RADIUS Access-Accept.
- Derive each tenant's IPv6 subnet on a port from a configured profile, the
  tenant ID and a per-port ID, so the same tenant gets a different, stable
  subnet on each port.
- Isolate tenants with ingress and egress ACLs, not VRFs or VLANs.
- Fail closed: a client is authorized only after its isolation ACLs are
  installed and reported active.
- Advertise aggregated tenant prefixes into BGP, with an optional route tag.
- Remove addresses, ACL entries and routes when sessions end and after a
  `pacd` restart.
- Leave ports without a profile, and PAC configurations without profiles,
  unchanged.

### 5.2 Exemptions

- No change to PAC authentication, the supplicant or RADIUS server behavior.
- No tenant-specific VLANs or VRFs.
- No new standard RADIUS attribute. The tenant ID uses the NVIDIA VSA
  `Nvidia-User-Tenant-ID`.
- No IPv4 forwarding changes and no DHCPv6 address assignment.
- MAB clients are not supported on tenant ports.

## 6. Architecture Design

The feature fits the existing SONiC architecture; no new container or daemon
is added. PAC stays in charge of the session and drives other components
through the databases they already consume:

```
 supplicant ──EAPOL── hostapd ──RADIUS── RADIUS server
                         │ tenant ID
                         ▼
                   pacd (authmgr + pacoper)
     ┌───────────────┬───┴──────────┬────────────────────┐
     ▼               ▼              ▼                    ▼
 STATE_DB        APPL_DB         APPL_DB              STATE_DB
 OPER_PORT       ACL_TABLE/      INTF_TABLE,          PAC_IPV6_ROUTED_PORT
 pac_routed      ACL_RULE        STATIC_ROUTE
     │               │              │                    │
     ▼               ▼              ▼                    ▼
 vlanmgrd        orchagent      orchagent,            bgpcfgd
 (leave/rejoin   (ACLs)         bgpcfgd (FRR static   (zebra router
  VLANs)                         route + route map)    advertisements)
```

`hostapd` does not program addresses, ACLs or BGP itself; it only passes the
tenant ID to `pacd` in the existing authorization message.

## 7. High-Level Design

This is a built-in SONiC feature, part of the PAC container.

### 7.1 Repositories and modules

| Repository | Module | Change |
| --- | --- | --- |
| sonic-wpa-supplicant | hostapd RADIUS client | Parse `Nvidia-User-Tenant-ID` and pass it to `pacd`. |
| sonic-buildimage | `src/sonic-pac` authmgr | Carry the tenant ID in the session; require it on tenant ports; authorize tenant sessions without a VLAN. |
| sonic-buildimage | `src/sonic-pac` pacoper | Profile evaluation, address generation, ACLs, routed-port handling, summary routes, STATE_DB records. |
| sonic-buildimage | `src/sonic-pac` nimsync, hostapdmgr | Ignore the `AF_BRIDGE` `RTM_DELLINK` a port sends when it leaves the bridge. |
| sonic-buildimage | `src/sonic-bgpcfgd` | Custom route tags on advertised static routes; router advertisements on routed tenant ports (`PacRouterAdvertMgr`). |
| sonic-buildimage | `src/sonic-yang-models` | `sonic-pac-ipv6.yang`. |
| sonic-swss | vlanmgrd | Remove and restore a port's VLAN memberships when PAC sets `pac_routed`. |
| sonic-utilities | `config pac ipv6-profile` | Profile, property and binding CLI with validation. |

The sonic-wpa-supplicant, sonic-swss and sonic-utilities changes merge first;
sonic-buildimage then picks them up with submodule updates.

**Prerequisites.** The feature also depends on changes that are not part of
it:

- **PAC in the image.** `src/sonic-pac` is in sonic-buildimage, but its build
  rules, Debian packaging, PAC container (`docker-pac`) and a YANG model for
  the existing PAC tables (`sonic-pac.yang`) are not, so PAC is not built into
  SONiC images today.
  [sonic-buildimage#18616](https://github.com/sonic-net/sonic-buildimage/pull/18616)
  proposes the container and build changes. The reference implementation of
  this feature carries equivalent changes (build rules, `docker-pac`,
  packaging, missing `fpinfra` headers, build warning fixes and
  `sonic-pac.yang`); they are a separate prerequisite, to be reconciled with
  #18616, not part of this feature.
- **EAPOL on VPP.** On the VPP platform, 802.1X frames reach hostapd only with
  [sonic-sairedis#2250](https://github.com/sonic-net/sonic-sairedis/pull/2250).

### 7.2 Tenant ID

The tenant ID is read from the NVIDIA vendor-specific attribute
`Nvidia-User-Tenant-ID` (vendor 5703, attribute 1, 32-bit integer). The
attribute is fixed; it is not configurable. `hostapd` passes it to authmgr with
the authentication result.

On a tenant port every client must carry a tenant ID; a client whose
Access-Accept has none is not authorized there, and RADIUS VLAN attributes are
ignored for tenant sessions. On a port without a profile the attribute is
ignored and PAC behaves as before.

### 7.3 IPv6 profiles and address generation

A profile is a set of bit-field properties that together build a 128-bit IPv6
address. `offset` counts bits from the most-significant bit. Bits not covered
by any property are zero.

| Field | Meaning |
| --- | --- |
| `route_tag` (profile) | Optional route tag for the profile's summary route, 3 to 4294967295. See [Summary routes](#77-summary-routes). |
| `type` | `literal` writes `value`; `tenant-id` writes the tenant ID; `port-id` writes the port ID of the bound interface. |
| `offset`, `length` | Bit range of the property. `offset + length` must not exceed 128. `literal` and `tenant-id` properties are at most 32 bits; `port-id` properties are at most 64 bits. |
| `value` | Unsigned decimal or `0x` hexadecimal value; required for `literal`, not allowed for other types. |
| `isolation` | Include this property's bits in the ACL isolation value and mask. Defaults to on for `tenant-id` and off otherwise. If no property sets it, the `tenant-id` bits are used. `literal` bits in front of the isolation bits are always added; see [ACL isolation policy](#76-acl-isolation-policy). |
| `summarize` | Summarize out this property and every bit after it. At most one property per profile, and never at offset 0. Defaults to off. |

The upper 64 bits form the `/64` the tenant gets on the port. A `literal`
property in bits 64-127 sets the switch's own interface identifier in that
`/64` (for example `::1`); without one the switch uses the all-zero
identifier. The address depends only on the profile, the tenant ID and the
port ID: all clients of one tenant on one port share the `/64` and the switch
address, and each host configures its own address in the `/64` with SLAAC.

**Port ID.** A binding's `port_id` is an explicit unsigned integer or `auto`.
`auto` uses the number in the SONiC interface name, so `Ethernet0` gets port
ID 0 and `Ethernet48` gets 48. The port ID is not derived from the port MAC:
front-panel ports normally share the system MAC, so a MAC-derived ID would be
the same on every port. The interface name is unique and stable across reboots
and link changes. A port ID must fit its property without truncation; with an
8-bit `port-id` property, `auto` works for `Ethernet0` to `Ethernet255`.

Example profile `TENANT-A`:

| Property | Type | Bits | Value |
| --- | --- | --- | --- |
| `PREFIX` | literal | 0-31 | `0xfd0007b0` |
| `TENANT-ID` | tenant-id | 32-47 | from RADIUS |
| `PORT-ID` | port-id, summarize | 48-63 | from the binding |
| `HOST` | literal | 112-127 | `1` |

Tenant 42 on `Ethernet4` gets `fd00:7b0:2a:4::/64` with switch address
`fd00:7b0:2a:4::1`, and contributes to the summary `fd00:7b0:2a::/48`.

### 7.4 Port mode

A tenant port is configured as an L2 access port: a VLAN member with no
`INTERFACE` entry. While no tenant session is authorized it behaves as any PAC
port, so unauthenticated traffic is blocked by PAC's L2 mechanisms. When the
first tenant session is authorized, PAC turns the port into a routed port;
after the last session ends it returns the port to its VLANs.

| | L2 (no session) | Routed (one or more tenant sessions) |
| --- | --- | --- |
| VLAN membership | Configured VLANs | None |
| Router interface | None | Created by PAC |
| IPv6 addresses | None | One `/64` per tenant on the port |
| Router advertisements | None | Sent for each `/64` |
| Isolation ACLs | None | Bound at ingress and egress |
| Summary routes | None | Advertised |

PAC never changes CONFIG_DB, so `config save` cannot capture the routed state:

- PAC sets `pac_routed` on the port in STATE_DB `OPER_PORT`. vlanmgrd removes
  the port's VLAN memberships from the kernel and APPL_DB, which also detaches
  it from the bridge. VLAN memberships configured while the port is routed are
  recorded and applied when it is released.
- PAC writes the router interface and each address, with prefix length 64, to
  APPL_DB `INTF_TABLE`, and installs the address on the kernel interface.
  orchagent creates the router interface only after the port has left its
  VLANs, traps the address to the CPU and installs the connected `/64`.
- bgpcfgd's `PacRouterAdvertMgr` watches STATE_DB `PAC_IPV6_ROUTED_PORT` and
  configures zebra to advertise each `/64` as an autonomous on-link prefix
  (`ipv6 nd prefix`) every 10 seconds. The short interval matters because
  hosts that were up before the port became routed do not send new router
  solicitations. When the port is released the advertisements stop
  (`ipv6 nd suppress-ra`).
- When the last session ends, PAC removes the addresses, flushes the kernel
  neighbors on the port (orchagent cannot remove a router interface that
  neighbor entries still reference), removes the router interface and clears
  `pac_routed`, so vlanmgrd restores the VLANs.
- Leaving the bridge produces an `AF_BRIDGE` `RTM_DELLINK` for the port.
  `pacd` and `hostapdmgrd` ignore it; it does not mean the link was deleted.

### 7.5 Authorization sequence

1. `hostapd` authenticates the supplicant, parses the tenant VSA and passes
   the tenant ID to authmgr with the result.
2. authmgr sees that the port has a profile, requires the tenant ID and
   authorizes the session without a VLAN. It removes the L2 discard entry that
   blocked the client before authentication.
3. pacoper evaluates the profile and builds the tenant's address, isolation
   value and mask, and summary prefix. It rejects the session if the address
   is already used by a session on another port.
4. pacoper writes the port's ACL tables and rules to APPL_DB and waits up to
   5 seconds for each table and rule to report `Active` in STATE_DB.
5. For the port's first session, pacoper sets `pac_routed` and waits up to
   5 seconds for the port to leave its VLANs.
6. pacoper installs the address (unless another session of the tenant on the
   port already did) and records the port in `PAC_IPV6_ROUTED_PORT`; bgpcfgd
   starts router advertisements.
7. pacoper adds the summary route and records the session in
   `PAC_AUTHENTICATED_CLIENT_OPER_TABLE`.

If step 4, 5 or 6 fails, pacoper rebuilds the ACL, port and address state from
the sessions that remain active and rejects the authorization. A failure in
step 7 also withdraws the summary route.

On logout or session end the order is reversed: withdraw the summary
contribution, remove the address once no session of the tenant on the port
uses it, release the port after its last session, and finally remove the
isolation ACLs, so a routed port is never left without them.

### 7.6 ACL isolation policy

pacoper owns the ACLs; operators do not configure them. It registers the
custom ACL table type `PAC_IPV6_SESSION_TYPE` (matches `SRC_IPV6`, `DST_IPV6`,
`IP_PROTOCOL`, `ICMPV6_TYPE`; action `PACKET_ACTION`; bind point `PORT`) and
creates two tables per routed port, `PAC6_INGRESS_<port>` and
`PAC6_EGRESS_<port>`. Each table has:

| Rule | Priority | Match | Action |
| --- | --- | --- | --- |
| `ALLOW_ND_133`..`ALLOW_ND_136` | 300 | `IP_PROTOCOL` 58, `ICMPV6_TYPE` 133, 134, 135 or 136 | Forward |
| `ALLOW_TENANT_<profile>_<group>` (one per tenant on the port) | 200 | `SRC_IPV6` and `DST_IPV6` both equal to the tenant's isolation value under its mask | Forward |
| `DROP_OTHER_IPV6` | 1 | `SRC_IPV6 ::/0` | Drop |

IPv4 and non-IP traffic are outside this rule set. The policy applies even
when the destination has no session on this switch, so it also isolates
tenants across switches.

The isolation mask covers the profile's isolation bits (by default the
`tenant-id` bits). PAC also adds every `literal` bit in front of the last
isolation bit. Literal bits are the same in every address a profile builds, so
this never changes which tenant peers match; it only also requires the
profile prefix. With the literal prefix first and the tenant ID right after
it, as in the example profile, the mask becomes a plain prefix length (`/48`).
This matters on platforms whose ACL engine matches IPv6 addresses only by
prefix length, such as the VPP ACL plugin. A profile that leaves gaps, for
example with a `port-id` property in front of the `tenant-id` property, works
only on platforms with arbitrary IPv6 masks; elsewhere the rule fails to
install and the client stays unauthorized. PAC logs a warning when it builds
such a mask.

Rule names are derived from the profile and isolation value, so they are
stable across retries. When the set of sessions changes, PAC installs and
confirms the new rules before deleting the ones no longer needed, and deletes
a port's tables after its last session.

### 7.7 Summary routes

Summarization uses a summarize-out model. When a profile has a property with
`summarize` set, the summary prefix is the session address truncated at that
property's offset. A profile without a summarize property assigns addresses
but advertises nothing.

PAC writes each summary to APPL_DB `STATIC_ROUTE` with `blackhole=true`,
`advertise=true`, `expiry=false`, plus `tag=<route_tag>` when the profile has
a route tag, and records it in STATE_DB `PAC_IPV6_ROUTE_SUMMARY` with
`prefix`, `session_count` and `route_tag`. The route stays while at least one
session contributes to it. PAC refuses to replace an existing APPL_DB or
CONFIG_DB static route at the same prefix, and rejects a session whose summary
already exists with a different route tag.

bgpcfgd's static-route manager encodes advertisement in the FRR route tag:
tag 1 means advertise and tag 2 means do not advertise, and
`route-map STATIC_ROUTE_FILTER permit 10` matches tag 1 for
`redistribute static`. A summary without a route tag uses tag 1. With route
tag `T` the route is installed as `ipv6 route <prefix> blackhole tag T`, and
bgpcfgd adds a matching route-map entry:

```
route-map STATIC_ROUTE_FILTER permit N
 match tag T
```

`N` is the lowest free sequence number from 100 upward, allocated per tag and
shared by every static route that uses the tag, from CONFIG_DB or APPL_DB.
bgpcfgd removes the entry with the last route using the tag, and re-adds all
custom-tag entries when redistribution is re-enabled. A custom tag is used only
for advertised routes; a route with `advertise=false` keeps tag 2.

The `tag` field of `STATIC_ROUTE` holds one tag per next hop (comma separated,
as in `sonic-static-route.yang`), while bgpcfgd installs a route with a single
tag. bgpcfgd therefore uses the tag only when every next hop carries the same
value from 3 to 4294967295. Otherwise it logs a warning and installs the route
with the default tag 1 or 2, as it did before custom tags were supported.

A session's summary prefix and route tag are fixed at authorization. Changing
`route_tag` or the profile's properties affects new sessions only.

### 7.8 Reauthentication and restart

**Reauthentication.** A new authorization for an existing client replaces its
session in the same way: the new ACL rules are installed and confirmed before
the old ones are removed, so the client is never left without isolation. If the
update fails, PAC restores the state of the sessions that are still recorded
and rejects the new authorization.

**Restart.** When `pacd` starts it deletes all PAC client records, withdraws
the summary routes listed in `PAC_IPV6_ROUTE_SUMMARY`, releases every port
listed in `PAC_IPV6_ROUTED_PORT` back to its VLANs, and removes all `PAC6_`
ACL tables. Clients then re-authenticate as on any PAC restart.

### 7.9 DB and schema changes

**CONFIG_DB** (new tables, `sonic-pac-ipv6.yang`):

| Table | Key | Fields |
| --- | --- | --- |
| `PAC_IPV6_PROFILE` | `<profile>` | `route_tag` (optional) |
| `PAC_IPV6_PROFILE_PROPERTY` | `<profile>|<property>` | `type`, `offset`, `length`, `value`, `isolation`, `summarize` |
| `PAC_PORT_IPV6_PROFILE` | `<interface>` | `profile`, `port_id` (`auto` by default) |

**APPL_DB** (written by PAC, existing schemas): `ACL_TABLE_TYPE_TABLE`,
`ACL_TABLE_TABLE`, `ACL_RULE_TABLE`, `INTF_TABLE`, `STATIC_ROUTE_TABLE`. PAC
sets the existing per-next-hop `tag` field of `STATIC_ROUTE` to a single value,
since a summary route has one (blackhole) next hop. bgpcfgd now uses the tag
as described in [Summary routes](#77-summary-routes).

**STATE_DB**:

| Table | Key | Fields | Change |
| --- | --- | --- | --- |
| `OPER_PORT` | `<interface>` | `pac_routed` | New field; read by vlanmgrd. |
| `PAC_IPV6_ROUTED_PORT` | `<interface>` | `addresses`, `prefix_length` | New table; read by bgpcfgd and by PAC after a restart. |
| `PAC_IPV6_ROUTE_SUMMARY` | `<prefix>` | `prefix`, `session_count`, `route_tag` | New table. |
| `PAC_AUTHENTICATED_CLIENT_OPER_TABLE` | `<interface>|<mac>` | `ipv6_profile`, `ipv6_address`, `tenant_id`, `isolation_id`, `isolation_mask`, `summary_prefix`, `route_tag` | New fields. Tenant sessions have `vlan_id` 0. |

### 7.10 Failure handling and security

| Condition | Result |
| --- | --- |
| Missing or out-of-range tenant ID on a tenant port | Not authorized. |
| Invalid profile, port ID that does not fit, or an unspecified, multicast or link-local address | Not authorized. |
| Address already used by a session on another port | Not authorized. |
| ACL table or rule not `Active` within 5 seconds (unsupported match, exhausted resources) | Not authorized. |
| Port does not leave its VLANs within 5 seconds | Port released back to L2; not authorized. |
| Summary route conflicts with an existing static route or another route tag | Not authorized. |

Isolation never depends on route export; a missing route only affects
reachability from outside the switch. Tenant IDs are logged as operational
data, never with credentials or shared secrets.

While a port is routed, PAC's per-MAC L2 blocking no longer applies to it. A
second host on the port that has not authenticated can send traffic: IPv6 is
limited by the isolation ACLs, which match addresses rather than MACs, and
IPv4 is not filtered by PAC. See [Open items](#14-openaction-items).

### 7.11 Serviceability and debug

- Per-session state is in `PAC_AUTHENTICATED_CLIENT_OPER_TABLE`; routed ports
  and summaries are in `PAC_IPV6_ROUTED_PORT` and `PAC_IPV6_ROUTE_SUMMARY`.
- ACL status is in STATE_DB `ACL_TABLE_TABLE` and `ACL_RULE_TABLE` under the
  `PAC6_` names.
- `pacd` logs port mode changes (`routed port`, `released to its VLANs`),
  ACL objects that do not become active, and isolation masks that are not a
  prefix length.

### 7.12 Platform dependencies

The platform's ACL implementation must support, at both ingress and egress
with a port bind point: masked `SRC_IPV6` and `DST_IPV6`, `IP_PROTOCOL`,
`ICMPV6_TYPE` and the forward/drop packet action. Platforms that match IPv6
only by prefix length need profiles whose isolation mask is a prefix length
(see [ACL isolation policy](#76-acl-isolation-policy)).

PAC itself needs EAPOL frames trapped to the CPU on every platform it runs
on; that is a precondition of PAC, not of this feature. The VPP platform does
this with
[sonic-sairedis#2250](https://github.com/sonic-net/sonic-sairedis/pull/2250).

### 7.13 Scalability

Each routed port has two ACL tables with `5 + T` rules each, where `T` is the
number of tenants with sessions on the port. For example, three ports with one
tenant each use 6 tables and 36 rules. Addresses and summary routes scale with
tenants per port and distinct summary prefixes, not with clients. Authorization
of the first session on a port takes longer than plain PAC because PAC waits
for the ACLs and the port mode change.

## 8. SAI API

No SAI API changes. The feature uses existing ACL objects and attributes
through orchagent:

- `SAI_ACL_TABLE_ATTR_ACL_STAGE` ingress and egress, bound to ports;
- `SAI_ACL_ENTRY_ATTR_FIELD_SRC_IPV6`, `SAI_ACL_ENTRY_ATTR_FIELD_DST_IPV6`
  (with masks), `SAI_ACL_ENTRY_ATTR_FIELD_IP_PROTOCOL`,
  `SAI_ACL_ENTRY_ATTR_FIELD_ICMPV6_TYPE`;
- `SAI_ACL_ENTRY_ATTR_ACTION_PACKET_ACTION`.

Router interfaces, addresses and routes use the existing router interface and
route APIs.

## 9. Configuration and management

### 9.1 Manifest

Not applicable; this is not an Application Extension.

### 9.2 CLI/YANG model Enhancements

The YANG model `sonic-pac-ipv6.yang` defines the three CONFIG_DB tables in
[DB and schema changes](#79-db-and-schema-changes). It enforces types and
ranges, including the route-tag range.

New `config` commands:

```shell
sudo config pac ipv6-profile add TENANT-A --route-tag 911
sudo config pac ipv6-profile property add TENANT-A PREFIX \
  --type literal --offset 0 --length 32 --value 0xfd0007b0
sudo config pac ipv6-profile property add TENANT-A TENANT-ID \
  --type tenant-id --offset 32 --length 16
sudo config pac ipv6-profile property add TENANT-A PORT-ID \
  --type port-id --offset 48 --length 16 --summarize
sudo config pac ipv6-profile property add TENANT-A HOST \
  --type literal --offset 112 --length 16 --value 1
sudo config pac ipv6-profile bind Ethernet0 TENANT-A --port-id auto
sudo config save -y
```

- `set <profile> --route-tag <tag>` / `set <profile> --no-route-tag` changes or
  removes the route tag.
- `property delete <profile> <property>` removes a property.
- `delete <profile>` removes a profile that has no properties and no bound
  interfaces.
- `unbind <interface>` removes a binding.

The CLI rejects:

- a route tag outside 3 to 4294967295 (bgpcfgd reserves tags 1 and 2);
- a property that overlaps another property or does not fit in 128 bits;
- a `literal` or `tenant-id` property longer than 32 bits, and a `literal`
  value that does not fit its length;
- a summarize property at offset 0, or a second summarize property;
- `bind` to an interface that is not a physical port, is not a VLAN member, or
  has an `INTERFACE` entry, or to a profile without a `tenant-id` property;
- an explicit port ID on a profile without a `port-id` property;
- a port ID that does not fit the `port-id` property, or that another
  interface bound to the same profile already uses.

Configuration loaded without the CLI is checked again by PAC when a client
authenticates (see [Failure handling](#710-failure-handling-and-security)).

No new `show` commands are added; see [Open items](#14-openaction-items).

### 9.3 Config DB Enhancements

See [DB and schema changes](#79-db-and-schema-changes). Existing PAC tables
are unchanged; a tenant port still needs the usual `PAC_PORT_CONFIG_TABLE`
entry and VLAN membership.

## 10. Warmboot and Fastboot Design Impact

PAC has no warm-reboot support, and this feature adds none. After a warm or
fast reboot, or any `pacd` restart, PAC clears its tenant state as described in
[Reauthentication and restart](#78-reauthentication-and-restart), tenant ports
return to L2 and clients re-authenticate. Tenant traffic is interrupted until
then. The feature adds nothing to the boot path and does not affect warm or
fast reboot of the rest of the system.

## 11. Memory Consumption

`pacd` keeps no new in-memory tables; tenant state lives in STATE_DB. Memory
use grows by a few STATE_DB fields per session and the per-port ACL, interface
and route entries listed in [Scalability](#713-scalability). Nothing is used
when no profile is configured.

## 12. Restrictions/Limitations

- IPv6 only; IPv4 traffic on routed tenant ports is not filtered by PAC.
- 802.1X only; MAB clients are not authorized on tenant ports.
- The tenant ID comes only from `Nvidia-User-Tenant-ID`.
- Unauthenticated hosts behind a routed tenant port are limited only by the
  isolation ACLs (see [Failure handling](#710-failure-handling-and-security)).
- On platforms that match IPv6 ACLs only by prefix length, the profile's
  isolation mask must be a prefix length.
- Profile changes apply to new sessions only.

## 13. Testing Requirements/Design

### 13.1 Unit Test cases

| Component | Tests |
| --- | --- |
| bgpcfgd | Custom-tag static routes: route-map entry allocation, sharing and release, per-next-hop tag lists, fallback to the default tag for unusable tags, `advertise=false`, redistribution re-enable (`test_static_rt.py`). Router advertisements on routed tenant ports: start, prefix changes, stop (`test_pac_ra.py`). |
| sonic-utilities | Profile, property and binding commands and every validation rule in [9.2](#92-cliyang-model-enhancements) (`pac_ipv6_profile_test.py`). |
| sonic-swss | vlanmgrd routed/released cycle, and VLAN memberships added or deleted while a port is routed (`vlanmgr_ut.cpp`). |
| sonic-yang-models | Sample configuration for the new tables. |

### 13.2 System Test cases

Run on a platform that enforces the ACLs in hardware or in the data plane,
checking traffic and counters, not only database state:

1. 802.1X authorization with a tenant ID: port becomes routed, `/64` and switch
   address installed, RAs received, host autoconfigures and reaches the switch.
2. Same-tenant hosts on different ports reach each other.
3. Hosts of different tenants cannot reach each other or each other's switch
   addresses, in either direction.
4. Missing tenant ID on a tenant port: not authorized.
5. Second client of the same tenant on a port shares the `/64`; a second
   tenant on the same port gets its own `/64` and ACL rule.
6. Logout, session timeout and link flap: address, ACLs and summary removed;
   port back in its VLANs.
7. Reauthentication: no gap in isolation.
8. `pacd` restart: all tenant state cleaned up, clients re-authenticate.
9. Summary routes: advertised to BGP peers with the route tag, reference
   counted, withdrawn after the last session; conflicting route tags rejected.
10. ACL installation failure: client stays unauthorized and the port stays L2.
11. Coexistence with user ACLs and with non-tenant PAC ports.

Cases 1-3 have been run manually on the SONiC VPP virtual switch, with
[sonic-sairedis#2250](https://github.com/sonic-net/sonic-sairedis/pull/2250),
three hosts and two tenants. sonic-mgmt test cases are an action item.

## 14. Open/Action items

- Get PAC built into SONiC images: reconcile the reference implementation's
  build changes with
  [sonic-buildimage#18616](https://github.com/sonic-net/sonic-buildimage/pull/18616)
  (see [Repositories and modules](#71-repositories-and-modules)).
- Restrict a routed tenant port to the MAC addresses of its authenticated
  clients.
- Decide whether the tenant attribute should be configurable or a standard
  attribute instead of the NVIDIA VSA.
- Add `show` commands for profiles, tenant sessions and summary routes.
- Add sonic-mgmt tests for the system test cases.
- Add unit tests for the authmgr and pacoper changes, and YANG model tests.
