# University campus network lab

Northmere Public University is a fictional medium-to-large university. Its five faculties each occupy an A block and a B block. The rectorate houses the campus cores, central IT, shared servers and the internet edge. The full campus has ten blocks and IOS files for all 22 network devices. The first Cisco Packet Tracer build uses both Engineering blocks, Natural Sciences A and the rectorate.

- [Topology, device models and cabling](docs/topology.md)
- [IPv4 addressing and access policy](docs/addressing-and-access.md)
- [Packet Tracer setup for SSH, services, clients and wireless](docs/packet-tracer-setup.md)
- [Rollout from the initial lab and templates for future expansion](docs/expansion-templates.md)
- [Acceptance tests and expected results](docs/test-plan.md)

## Device configurations

| Device | Model | IOS file | Stage |
|---|---|---|---|
| CORE1 | 3650-24PS | [core1.ios](configs/core1.ios) | Initial |
| CORE2 | 3650-24PS | [core2.ios](configs/core2.ios) | Initial |
| D-ENG | 3650-24PS | [engineering-distribution.ios](configs/engineering-distribution.ios) | Initial |
| D-SCI | 3650-24PS | [natural-sciences-distribution.ios](configs/natural-sciences-distribution.ios) | Initial |
| ENG-A | 2960-24TT | [engineering-a-access.ios](configs/engineering-a-access.ios) | Initial |
| ENG-B | 2960-24TT | [engineering-b-access.ios](configs/engineering-b-access.ios) | Initial |
| SCI-A | 2960-24TT | [natural-sciences-a-access.ios](configs/natural-sciences-a-access.ios) | Initial |
| REC-SW | 2960-24TT | [rectorate-access.ios](configs/rectorate-access.ios) | Initial |
| EDGE | 2911 | [campus-edge.ios](configs/campus-edge.ios) | Initial |
| ISP | 2911 | [simulated-isp.ios](configs/simulated-isp.ios) | Initial |
| SCI-B | 2960-24TT | [natural-sciences-b-access.ios](configs/natural-sciences-b-access.ios) | Campus |
| D-MED | 3650-24PS | [health-sciences-distribution.ios](configs/health-sciences-distribution.ios) | Campus |
| MED-A | 2960-24TT | [health-sciences-a-access.ios](configs/health-sciences-a-access.ios) | Campus |
| MED-B | 2960-24TT | [health-sciences-b-access.ios](configs/health-sciences-b-access.ios) | Campus |
| D-HUM | 3650-24PS | [humanities-distribution.ios](configs/humanities-distribution.ios) | Campus |
| HUM-A | 2960-24TT | [humanities-a-access.ios](configs/humanities-a-access.ios) | Campus |
| HUM-B | 2960-24TT | [humanities-b-access.ios](configs/humanities-b-access.ios) | Campus |
| D-BUS | 3650-24PS | [public-affairs-distribution.ios](configs/public-affairs-distribution.ios) | Campus |
| BUS-A | 2960-24TT | [public-affairs-a-access.ios](configs/public-affairs-a-access.ios) | Campus |
| BUS-B | 2960-24TT | [public-affairs-b-access.ios](configs/public-affairs-b-access.ios) | Campus |
| H1 | 3650-24PS | [public-affairs-handoff-1.ios](configs/public-affairs-handoff-1.ios) | Campus fiber |
| H2 | 3650-24PS | [public-affairs-handoff-2.ios](configs/public-affairs-handoff-2.ios) | Campus fiber |

## Build on Windows

1. Install Cisco Packet Tracer for Windows from Cisco Networking Academy and create a blank project. For a staged build, place and label the ten **Initial** devices first. Use the topology schedule to wire the routed copper inter-core link on **Gi1/0/1 at both ends**. For faculty uplinks, verify the fiber module and actual IOS port names on one link. Use the [faculty copper substitution](docs/topology.md#faculty-copper-substitution) if needed and adjust the interface and OSPF references together.
2. Apply the IOS files in this order from each device's privileged EXEC prompt (`#`): cores, ISP and EDGE, faculty distribution, then REC-SW and block access. Configure H1/H2 before D-BUS when using fiber. The full-campus files can also be used for the initial stage. The uncabled interfaces on CORE1/CORE2 and D-SCI do not carry traffic. Apply the full files to fresh devices and follow the [interactive SSH setup](docs/packet-tracer-setup.md#ios-ssh-setup) when you reach RSA key generation. Pause if IOS rejects a command, check the available syntax with `?`, and confirm the resulting running configuration before proceeding.
3. Check both directions of the core link with `ping 10.254.0.42` from CORE1 and `ping 10.254.0.41` from CORE2. Check the routed ports, trunks, and OSPF neighbors and routes as additional devices come up. CORE1 is the sole gateway for the rectorate VLANs.
4. Add the Server-PT hosts, IT workstations, and cameras. Follow the [GUI guide](docs/packet-tracer-setup.md) to enter static addresses, DNS records and web services. Add five DHCP pools and three APs per connected block, for **50 pools and 30 APs** in the full build. Follow the [rollout checklist](docs/expansion-templates.md#extend-an-existing-initial-lab) if expanding an existing project.
5. Run the [acceptance tests](docs/test-plan.md), including primary uplink failure in each faculty for the full build. Record any simulator substitutions and observed results. After verification, run `copy running-config startup-config` on the IOS devices and save the project locally as a `.pkt`.

Packet Tracer tests are pending. [Rectorate gateway redundancy and RADIUS/802.1X](docs/test-plan.md#open-items) are tracked separately.

## License

[MIT License](LICENSE). Original campus laboratory configuration files and documentation only. Cisco IOS, Packet Tracer, trademarks and separately licensed material are excluded. See [license scope](LICENSE-SCOPE.md). All third-party terms remain applicable.
