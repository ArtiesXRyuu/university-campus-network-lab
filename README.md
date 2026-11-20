# University campus network lab

Northmere Public University is a fictional medium-to-large university. Its five faculties each occupy an A block and a B block. The rectorate houses the campus cores, central IT, shared servers and the internet edge. The full design has ten blocks. The first Cisco Packet Tracer build uses both Engineering blocks, Natural Sciences A and the rectorate.

- [Topology, device models and cabling](docs/topology.md)
- [IPv4 addressing and access policy](docs/addressing-and-access.md)
- [Packet Tracer GUI setup for services, clients and wireless](docs/packet-tracer-setup.md)
- [Templates for the remaining faculties and blocks](docs/expansion-templates.md)
- [Acceptance tests and expected results](docs/test-plan.md)

## Initial device configurations

| Device | Model | IOS file |
|---|---|---|
| CORE1 | 3650-24PS | [core1.ios](configs/core1.ios) |
| CORE2 | 3650-24PS | [core2.ios](configs/core2.ios) |
| D-ENG | 3650-24PS | [engineering-distribution.ios](configs/engineering-distribution.ios) |
| D-SCI | 3650-24PS | [natural-sciences-distribution.ios](configs/natural-sciences-distribution.ios) |
| ENG-A | 2960-24TT | [engineering-a-access.ios](configs/engineering-a-access.ios) |
| ENG-B | 2960-24TT | [engineering-b-access.ios](configs/engineering-b-access.ios) |
| SCI-A | 2960-24TT | [natural-sciences-a-access.ios](configs/natural-sciences-a-access.ios) |
| REC-SW | 2960-24TT | [rectorate-access.ios](configs/rectorate-access.ios) |
| EDGE | 2911 | [campus-edge.ios](configs/campus-edge.ios) |
| ISP | 2911 | [simulated-isp.ios](configs/simulated-isp.ios) |

## Build on Windows

1. Install Cisco Packet Tracer for Windows from Cisco Networking Academy and create a blank project. Place and label the ten devices in the table. Use the topology schedule to wire the routed copper inter-core link on **Gi1/0/1 at both ends**. For faculty uplinks, verify the fiber module and actual IOS port names on one link. Use the [faculty copper substitution](docs/topology.md#device-and-port-schedule) if needed and adjust the interface and OSPF references together.
2. Apply the IOS files in this order from each device's privileged EXEC prompt (`#`): CORE1 and CORE2, ISP and EDGE, D-ENG and D-SCI, then REC-SW and the three block access switches. Replace `REPLACE_WITH_UNIQUE_LAB_SECRET` with a lab-only secret for each managed device. Apply the files to fresh devices. Pause if IOS rejects a command, check the available syntax with `?`, and confirm the resulting running configuration before proceeding.
3. Check both directions of the core link with `ping 10.254.0.42` from CORE1 and `ping 10.254.0.41` from CORE2. Check the routed ports, trunks, and OSPF neighbors and routes as additional devices come up. CORE1 is the sole gateway for the rectorate VLANs.
4. Add the Server-PT hosts, IT workstations, and cameras. Follow the [GUI guide](docs/packet-tracer-setup.md) to enter static addresses, fifteen DHCP pools, DNS records and web services. Then attach the wired clients, configure the nine bridged APs, and join the wireless clients.
5. Run the [acceptance tests](docs/test-plan.md), including an Engineering primary uplink failure. Record any simulator substitutions and observed results. After verification, run `copy running-config startup-config` on the IOS devices and save the project locally as a `.pkt`.

The IOS files and GUI settings are ready for review. Packet Tracer acceptance tests are pending.
