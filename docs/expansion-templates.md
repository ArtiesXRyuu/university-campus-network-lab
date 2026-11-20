# Campus expansion templates

Use the [port schedule](topology.md#device-and-port-schedule) and [per-role addressing](addressing-and-access.md#block-vlans-and-scopes) as the source for each addition. The initial IOS files are the starting templates. Review substitutions before entering them on a device.

## Faculty distribution and core uplinks

Copy [D-ENG](../configs/engineering-distribution.ios) for a new A/B faculty. Keep the A and B block sections and use distribution copper ports Gi1/0/1 and Gi1/0/2 respectively. Replace the hostname, VLAN labels and IDs, ingress ACL names and source networks, SVI addresses, faculty /16 OSPF match and Loopback0/router ID. Keep the existing role destinations and relay server. Set the local routed uplink addresses below, then update both cores using the port and IP pairs. Every link uses mask `255.255.255.252`.

| Distribution | Block VLANs A / B | OSPF faculty match | Loopback and router ID | CORE1 port, core IP → D Gi1/1/1 IP | CORE2 port, core IP → D Gi1/1/2 IP |
|---|---|---|---|---|---|
| D-MED | 301–307 / 321–327 | 10.30.0.0/16 | 10.254.255.13 | Gi1/1/3, 10.254.0.17 → 10.254.0.18 | Gi1/1/3, 10.254.0.21 → 10.254.0.22 |
| D-HUM | 401–407 / 421–427 | 10.40.0.0/16 | 10.254.255.14 | Gi1/1/4, 10.254.0.25 → 10.254.0.26 | Gi1/1/4, 10.254.0.29 → 10.254.0.30 |
| D-BUS | 501–507 / 521–527 | 10.50.0.0/16 | 10.254.255.15 | Gi1/0/4 via H1, 10.254.0.33 → 10.254.0.34 | Gi1/0/4 via H2, 10.254.0.37 → 10.254.0.38 |

Apply the following fragment to each routed endpoint. Use the OSPF network address of the local /30 and set cost 10 on the CORE1 link and 30 on the CORE2 link, at both ends. Existing OSPF process 10 retains passive-by-default behavior. For a newly configured distribution switch retain the template's Loopback0, unique router ID and area 0 matches for the loopback and faculty /16.

```ios
interface <LOCAL_GIGABITETHERNET_PORT>
 no switchport
 ip address <LOCAL_LINK_IP> 255.255.255.252
 ip ospf cost <10_OR_30>
 no shutdown
exit
router ospf 10
 no passive-interface <LOCAL_GIGABITETHERNET_PORT>
 network <TRANSIT_NETWORK> 0.0.0.3 area 0
exit
```

The corresponding primary and secondary network addresses are `10.254.0.16` and `10.254.0.20` for MED, `10.254.0.24` and `10.254.0.28` for HUM, and `10.254.0.32` and `10.254.0.36` for BUS. For the copper-only build, substitute the documented uplink ports. Keep the same addresses and OSPF costs.

For the fiber BUS design, use the following on each 3650 handoff. Set the hostname to H1 or H2 and connect the ports as shown in the topology schedule. VLAN 901 stays local to each handoff.

```ios
vlan 901
 name BUS-FIBER-HANDOFF
exit
interface GigabitEthernet1/0/1
 switchport mode access
 switchport access vlan 901
 no shutdown
exit
interface GigabitEthernet1/1/1
 switchport mode access
 switchport access vlan 901
 no shutdown
exit
```

## Block access and services

On distribution, clone the matching A or B section from D-ENG. Rename the VLANs and ACLs (`V<VLAN>-IN`), update the SVI gateway and mask and each ACE's source network and wildcard. Use `0.0.3.255` for /22 students and guests and `0.0.0.255` for other roles. Retain VLAN 999 and the role-specific destination rules. Bind role 1–6 ACLs inbound and keep the relay to `10.60.10.10` for roles 1–5 only. Create and allow the new range plus 999 on both ends of the block trunk.

On the access switch, copy [ENG-A](../configs/engineering-a-access.ios). Replace the hostname, VLAN IDs and names, trunk allowlist, access-port VLAN IDs, management SVI and default gateway. Keep the Fa0/1–8 role order and the Gi0/1 trunk. Use the table below for all seven remaining switches. Both management addresses use /24. CORE1's IT ACL already includes these planned management subnets. If adding a new subnet beyond the table, put its two permitted SSH/ICMP pairs for IT-01 and IT-02 before the terminal deny.

| Device | Distribution trunk port | Block VLANs | Access switch management IP | Default gateway | Guest NAT network |
|---|---|---|---|---|---|
| SCI-B | D-SCI Gi1/0/2 | 221–227 | 10.20.49.2 | 10.20.49.1 | 10.20.44.0/22 |
| MED-A | D-MED Gi1/0/1 | 301–307 | 10.30.17.2 | 10.30.17.1 | 10.30.12.0/22 |
| MED-B | D-MED Gi1/0/2 | 321–327 | 10.30.49.2 | 10.30.49.1 | 10.30.44.0/22 |
| HUM-A | D-HUM Gi1/0/1 | 401–407 | 10.40.17.2 | 10.40.17.1 | 10.40.12.0/22 |
| HUM-B | D-HUM Gi1/0/2 | 421–427 | 10.40.49.2 | 10.40.49.1 | 10.40.44.0/22 |
| BUS-A | D-BUS Gi1/0/1 | 501–507 | 10.50.17.2 | 10.50.17.1 | 10.50.12.0/22 |
| BUS-B | D-BUS Gi1/0/2 | 521–527 | 10.50.49.2 | 10.50.49.1 | 10.50.44.0/22 |

Add five DHCP pools per block using the address plan and the same [GUI field mapping](packet-tracer-setup.md#central-dhcp). The guest pool uses `198.51.100.10` for DNS. Other pools use `10.60.10.20`. Add `permit <GUEST_NETWORK> 0.0.3.255` under the existing EDGE `ip access-list standard NAT-GUESTS` for each added block. Keep the existing overload on EDGE Gi0/2. Use a block-specific suffix for the three SSIDs and repeat the access, DHCP, and failover checks for the new topology.

## Worked example — SCI-B access switch

Use the [complete SCI-B access configuration](../configs/templates/natural-sciences-b-access.ios). It uses the same port layout as SCI-A, with VLANs 221–227 on Gi0/1, native VLAN 999, and management on VLAN 227 at `10.20.49.2/24`. On D-SCI, clone the D-ENG Foundry B section with VLANs 121–127 replaced by 221–227, labels changed to SCI-B and the source/gateway prefix `10.10.` changed to `10.20.`. Keep Gi1/0/2, the existing D-SCI OSPF process and its `10.20.0.0 0.0.255.255` match. Add the five SCI-B DHCP pools and this EDGE entry.

```ios
ip access-list standard NAT-GUESTS
 permit 10.20.44.0 0.0.3.255
exit
```
