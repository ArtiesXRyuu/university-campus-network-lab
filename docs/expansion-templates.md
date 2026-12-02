# Campus rollout and expansion templates

## Prior configuration coverage

This inventory compares the start of the full-campus rollout with the topology and address plans.

| Area | IOS already covered | Links already covered | Service settings already covered |
|---|---|---|---|
| Engineering / Foundry A and B | D-ENG, ENG-A, ENG-B | Two routed core uplinks and both block trunks | Ten DHCP pools, six SSIDs, two camera addresses, two guest PAT entries |
| Natural Sciences / Observatory A and B | D-SCI and SCI-A in the initial files. SCI-B had an access-switch example. | Both D-SCI core uplinks and the SCI-A trunk. SCI-B was listed in the plan without a D-SCI trunk or SVIs. | Five DHCP pools, three SSIDs, one camera address and one guest PAT entry for SCI-A |
| Health Sciences / Willow A and B | Models and values documented | Both uplinks and block trunks listed | VLAN, scope and policy values documented |
| Humanities / Lantern A and B | Models and values documented | Both uplinks and block trunks listed | VLAN, scope and policy values documented |
| Public Affairs / Forum A and B | Models and values documented, with an H1/H2 handoff snippet | Both routed paths via handoffs and the block trunks listed | VLAN, scope and policy values documented |
| Rectorate and ISP | CORE1, CORE2, REC-SW, EDGE and ISP. EDGE PAT covered three guest subnets. | Inter-core, both edge uplinks, Rectorate trunk and ISP links | Central DHCP/DNS/HTTP, two IT PCs and simulated public DNS/HTTP documented. CORE1 hosts all Rectorate gateways. |

## Extend an existing initial lab

1. Review the [full device map](../README.md#device-configurations). Apply the added faculty uplink stanzas and OSPF port and network entries on CORE1 and CORE2. Preserve the core-to-core and edge links. Apply the existing or substituted interfaces consistently at both ends using the [port schedule](topology.md#device-and-port-schedule).
2. On D-SCI apply the **Observatory B** section from the [full distribution file](../configs/natural-sciences-distribution.ios). It adds Gi1/0/2, VLANs 221–227, SVIs, ACLs and relays within the existing faculty OSPF match. Apply the [SCI-B access file](../configs/natural-sciences-b-access.ios) to the new switch. Its Gi0/1 trunk uses native VLAN 999 and its VLAN 227 management address is 10.20.49.2/24, with gateway 10.20.49.1.
3. Apply the D-MED, D-HUM and D-BUS distribution files and the six corresponding access files. For fiber on D-BUS, apply H1 and H2 before cabling. Each handoff bridges its own VLAN 901 segment with two access ports.
4. Add the seven missing guest networks to the existing EDGE NAT-GUESTS list using the [full EDGE file](../configs/campus-edge.ios). Keep overload on Gi0/2. Add 35 DHCP pools, 21 APs and seven camera surrogates using the [service guide](packet-tracer-setup.md). Verify the expanded lab against the [acceptance plan](test-plan.md).

## Adapt the configurations for a future block or faculty

Use the [address allocation rules](addressing-and-access.md) to allocate a unique subnet, a free VLAN range on the target distribution switch, and unused ports. Use the full D-ENG and ENG-A files as templates for distribution and access. For a new faculty, allocate an unused /16 from the campus plan, two unused transit /30s and a unique loopback and router ID. Add a routed stanza and a non-passive area 0 OSPF interface at each end, with costs 10 on the CORE1 link and 30 on the CORE2 link, at both endpoints.

For each new block, change the VLAN labels, IDs, gateways, access-switch management address and default gateway. Change the ingress ACL names and source networks. Keep approved role destinations and the DHCP relay server. Use wildcard 0.0.3.255 for /22s and 0.0.0.255 for /24s. Use the same allowed list and native VLAN 999 on both ends of the trunk. Add a pool for each of the five user VLANs, one PAT permit for the guest /22, and both IT source hosts' SSH and ICMP permits for the new management subnet before the terminal deny. Give the three SSIDs a unique block suffix.
