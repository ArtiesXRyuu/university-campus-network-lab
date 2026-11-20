# Campus topology

Northmere Public University uses one multilayer distribution switch per faculty and one representative access switch per block. Expand a real block with additional access switches and APs as its port count and coverage require. Distribution switches own the block VLAN gateways. Block VLANs stay inside each faculty. The rectorate access switch carries the central VLANs to CORE1. The faculty and edge links run OSPF area 0. Solid faculty links are primary fiber paths and dotted faculty links are secondary fiber paths.

```mermaid
flowchart TB
  subgraph Rectorate
    C1[CORE1]
    C2[CORE2]
    CE[Campus edge]
    RA[Rectorate access]
    IT[Central IT workstations]
    SERV[DHCP and DNS / learning / teaching / admin / CCTV]
    C1 ---|Routed OSPF| C2
    C1 ---|Routed OSPF| CE
    C2 ---|Routed OSPF| CE
    C1 ---|802.1Q trunk| RA
    RA --- IT
    RA --- SERV
  end
  CE ---|Routed ISP handoff| ISP[Simulated ISP router]
  ISP --- WEB[Simulated public DNS and web]
  C1 ---|Fiber| ENG[Engineering distribution]
  C2 -.-|Fiber| ENG
  C1 ---|Fiber| SCI[Natural Sciences distribution]
  C2 -.-|Fiber| SCI
  C1 ---|Fiber| MED[Health Sciences distribution]
  C2 -.-|Fiber| MED
  C1 ---|Fiber| HUM[Humanities distribution]
  C2 -.-|Fiber| HUM
  C1 ---|Fiber via H1| BUS[Public Affairs distribution]
  C2 -.-|Fiber via H2| BUS
  ENG --- EA[Foundry A]
  ENG --- EB[Foundry B]
  SCI --- SA[Observatory A]
  SCI --- SB[Observatory B]
  MED --- MA[Willow A]
  MED --- MB[Willow B]
  HUM --- HA[Lantern A]
  HUM --- HB[Lantern B]
  BUS --- BA[Forum A]
  BUS --- BB[Forum B]
```

Engineering and Natural Sciences distribution, Foundry A/B and Observatory A, and all rectorate and ISP devices form the first build. Each block link drawn from distribution to access is a copper trunk. Engineering and Natural Sciences A each have their own user VLANs during the initial build.

## Device and port schedule

| Device IDs | Packet Tracer selection | Quantity full / initial |
|---|---|---:|
| CORE1, CORE2, D-ENG, D-SCI, D-MED, D-HUM, D-BUS, H1, H2 | Multilayer Switch 3650-24PS | 9 / 4 |
| ENG-A/B, SCI-A/B, MED-A/B, HUM-A/B, BUS-A/B, REC-SW | Switch 2960-24TT | 11 / 4 |
| EDGE, ISP | Router 2911 | 2 / 2 |
| DHCP, DNS, four application hosts, PUBLIC, camera surrogates | Server-PT | 17 / 10 |
| Representative wired clients and two IT workstations | PC-PT | 42 / 14 |
| Staff, student and guest wireless clients | Laptop-PT with supported wireless NIC | 30 / 9 |
| One bridge AP per role per block in the demonstration | AccessPoint-PT | 30 / 9 |

One Server-PT camera surrogate per built block supports a deterministic HTTP test. In the final deployment use IP cameras and a recorder that supports their approved protocols. The uplink assumptions are `Gi1/1/1–4` on the 3650 with a compatible fiber uplink module and matching optics at both ends. Verify the module names, ports, transceiver support and link state on your release. The D-BUS uplinks use two separate Layer 2 handoffs so the two cores each require only four fiber ports. H1 and H2 each bridge exactly one isolated two-port segment using local VLAN 901. The faculty-to-core IP link remains a /30 routed adjacency.

| End A (port) | End B (port) | Link | End A / End B IPv4 |
|---|---|---|---|
| CORE1 Gi1/1/1 | D-ENG Gi1/1/1 | Fiber, routed | 10.254.0.1 / 10.254.0.2 |
| CORE2 Gi1/1/1 | D-ENG Gi1/1/2 | Fiber, routed | 10.254.0.5 / 10.254.0.6 |
| CORE1 Gi1/1/2 | D-SCI Gi1/1/1 | Fiber, routed | 10.254.0.9 / 10.254.0.10 |
| CORE2 Gi1/1/2 | D-SCI Gi1/1/2 | Fiber, routed | 10.254.0.13 / 10.254.0.14 |
| CORE1 Gi1/1/3 | D-MED Gi1/1/1 | Fiber, routed | 10.254.0.17 / 10.254.0.18 |
| CORE2 Gi1/1/3 | D-MED Gi1/1/2 | Fiber, routed | 10.254.0.21 / 10.254.0.22 |
| CORE1 Gi1/1/4 | D-HUM Gi1/1/1 | Fiber, routed | 10.254.0.25 / 10.254.0.26 |
| CORE2 Gi1/1/4 | D-HUM Gi1/1/2 | Fiber, routed | 10.254.0.29 / 10.254.0.30 |
| CORE1 Gi1/0/4 | H1 Gi1/0/1 | Copper, routed at core and VLAN 901 access at H1 | 10.254.0.33 / — |
| H1 Gi1/1/1 | D-BUS Gi1/1/1 | Fiber, VLAN 901 access at H1 and routed at faculty | — / 10.254.0.34 |
| CORE2 Gi1/0/4 | H2 Gi1/0/1 | Copper, routed at core and VLAN 901 access at H2 | 10.254.0.37 / — |
| H2 Gi1/1/1 | D-BUS Gi1/1/2 | Fiber, VLAN 901 access at H2 and routed at faculty | — / 10.254.0.38 |
| CORE1 Gi1/0/1 | CORE2 Gi1/0/1 | Copper, routed | 10.254.0.41 / 10.254.0.42 |
| CORE1 Gi1/0/2 | EDGE Gi0/0 | Copper, routed | 10.254.0.45 / 10.254.0.46 |
| CORE2 Gi1/0/2 | EDGE Gi0/1 | Copper, routed | 10.254.0.49 / 10.254.0.50 |
| EDGE Gi0/2 | ISP Gi0/0 | Copper, routed | 192.0.2.2 / 192.0.2.1 |
| ISP Gi0/1 | PUBLIC FastEthernet0 | Copper, ISP LAN | 198.51.100.1 / 198.51.100.10 |
| CORE1 Gi1/0/3 | REC-SW Gi0/1 | Copper, trunk VLANs 601, 610, 620, 630 and 999 | — |

| Distribution port | Block access port | Link |
|---|---|---|
| D-ENG Gi1/0/1 | ENG-A Gi0/1 | Copper trunk, 101–107 and 999 |
| D-ENG Gi1/0/2 | ENG-B Gi0/1 | Copper trunk, 121–127 and 999 |
| D-SCI Gi1/0/1 | SCI-A Gi0/1 | Copper trunk, 201–207 and 999 |
| D-SCI Gi1/0/2 | SCI-B Gi0/1 | Copper trunk, 221–227 and 999 |
| D-MED Gi1/0/1 | MED-A Gi0/1 | Copper trunk, 301–307 and 999 |
| D-MED Gi1/0/2 | MED-B Gi0/1 | Copper trunk, 321–327 and 999 |
| D-HUM Gi1/0/1 | HUM-A Gi0/1 | Copper trunk, 401–407 and 999 |
| D-HUM Gi1/0/2 | HUM-B Gi0/1 | Copper trunk, 421–427 and 999 |
| D-BUS Gi1/0/1 | BUS-A Gi0/1 | Copper trunk, 501–507 and 999 |
| D-BUS Gi1/0/2 | BUS-B Gi0/1 | Copper trunk, 521–527 and 999 |

| Switch and port | Endpoint and port | Link |
|---|---|---|
| Each block Fa0/1, /2, /3, /4 | Academic, student, administrative and security PC respectively, FastEthernet0 on each | Access, role suffix 1, 2, 3, 4 respectively |
| Each block Fa0/5 | Camera surrogate FastEthernet0 | Access, camera VLAN suffix 6 |
| Each block Fa0/6–8 | Academic, student and guest AP respectively, Port 0 on each | Access, role suffix 1, 2, 5 respectively |
| Each block, via its three APs | One Laptop-PT Wireless0 per SSID | Wireless into the AP's access VLAN |
| REC-SW Fa0/1–2 | IT-01, IT-02 FastEthernet0 | Access VLAN 601 |
| REC-SW Fa0/3–4 | DHCP, DNS FastEthernet0 | Access VLAN 610 |
| REC-SW Fa0/5–8 | Learning, Teaching, Admin, CCTV FastEthernet0 respectively | Access VLAN 620 |

Configure native VLAN 999 at both ends of every trunk. Keep it without hosts or an SVI. The [device map](../README.md#device-configurations) contains IOS files for all scheduled network devices. H1 and H2 each bridge their own local VLAN 901 between the two listed ports. They have no IP interface and use console management.

### Faculty copper substitution

Use the copper ports below if a faculty fiber link cannot be brought up. Keep the /30 addresses, OSPF costs, and network statements. Move the routed interface stanza and the OSPF non-passive interface reference to the substitute port at both ends. When converting an existing setup, shut down the old port and remove its IP before assigning that IP to the new port.

| Distribution | CORE1 copper port | Distribution to CORE1 | CORE2 copper port | Distribution to CORE2 |
|---|---|---|---|---|
| D-ENG | Gi1/0/11 | Gi1/0/23 | Gi1/0/11 | Gi1/0/24 |
| D-SCI | Gi1/0/12 | Gi1/0/23 | Gi1/0/12 | Gi1/0/24 |
| D-MED | Gi1/0/13 | Gi1/0/23 | Gi1/0/13 | Gi1/0/24 |
| D-HUM | Gi1/0/14 | Gi1/0/23 | Gi1/0/14 | Gi1/0/24 |
| D-BUS | Gi1/0/15 | Gi1/0/23 | Gi1/0/15 | Gi1/0/24 |

For D-BUS, each direct copper substitution bypasses its corresponding H1 or H2. Omit both handoffs for a fully copper-only build. Keep the dedicated CORE1–CORE2 copper link on Gi1/0/1 at both ends.

## Routing and failure boundaries

Use OSPF process 10, area 0, with passive interfaces by default. Enable adjacency only on the routed campus links. Configure cost 10 in both directions on primary faculty paths, 30 on secondary paths, 5 on the core interconnect, and 10 on each edge-to-core link. Each multilayer core and distribution switch advertises its active routed SVIs and a /32 loopback in area 0. Assign 10.254.255.1–2 to the cores, .11–.15 to distribution switches in faculty order, and .254 to EDGE. The edge advertises its static default into OSPF when present. ISP runs no campus OSPF.

Each faculty can reach the core through either uplink. A failed primary Engineering uplink should reconverge through CORE2 and then CORE1 for rectorate services. CORE1 is the sole gateway for the central VLANs, and each block, distribution switch and ISP edge router remains a single-device failure domain. The full-campus test plan exercises each faculty's primary uplink independently. The campus uses one simulated edge and ISP. Production expansion would need a redundant rectorate access/gateway design, dual distribution switches where warranted, redundant edge devices and independent ISP circuits. Size fiber speed, access port counts and AP density from demand and a site survey. The 1 Gb/s Packet Tracer links represent the routing design.

## Configuration files

The [README device map](../README.md#device-configurations) lists the standalone IOS file for every network device in the full campus. Use the [GUI setup](packet-tracer-setup.md) for the endpoints and [rollout checklist](expansion-templates.md) to extend an existing initial lab. EDGE advertises its static default toward the campus and overloads the ten guest networks on its ISP-facing interface. The simulated ISP is console-managed and needs only its connected routes.

## Packet Tracer command checks

Confirm interface names and use `show ip interface brief`, `show interfaces trunk` and `show ip ospf neighbor`. Verify `no switchport` on uplinks, `ip routing` on the 3650s, named extended ACLs on SVIs, DHCP relay, OSPF passive interfaces and costs, RSA key syntax and the VTY range, and NAT overload on the 2911. If the NAT command rejects a named standard ACL, use a free numbered standard ACL with the same permit entries and reference that number. Check IOS help (`?`) against the selected image before substituting syntax and rerun the affected test afterward. Verify ACL counters with `show access-lists` if implemented, or inspect dropped PDUs in Simulation mode.
