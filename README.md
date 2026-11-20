# University campus network lab

Northmere Public University is a fictional medium-to-large university. Its five faculties each occupy an A block and a B block. The rectorate houses the campus cores, central IT, shared servers and the internet edge. The full design has ten blocks. The first Cisco Packet Tracer build uses both Engineering blocks, Natural Sciences A and the rectorate.

- [Topology, Packet Tracer devices and cabling](docs/topology.md)
- [IPv4 addressing, services and access policy](docs/addressing-and-access.md)
- [Acceptance tests and expected results](docs/test-plan.md)
- [Core pair](configs/campus-core.ios), [Engineering distribution](configs/engineering-distribution.ios) and [Engineering A access](configs/engineering-a-access.ios) IOS drafts

## Build on Windows

1. Install Cisco Packet Tracer for Windows from Cisco Networking Academy. Create a blank project. Place two 3650-24PS cores, two 3650-24PS faculty distribution switches, four 2960-24TT access switches (three blocks and the rectorate), and two 2911 routers (campus edge and ISP). Add endpoints and Server-PT devices from the topology table.
2. Test one fiber link between the installed 3650 models before wiring the rest. Verify the uplink module, actual CLI interface names and routed-port support. Use the documented copper mapping if your Packet Tracer version cannot model the fiber path. Record the substitution in the test plan.
3. Wire the initial links. From privileged EXEC mode, apply the core, Engineering distribution and Engineering A access drafts one device section at a time. Build Engineering B and Natural Sciences A using the substitutions in the topology guide. Configure the rectorate access switch, edge and ISP from the same guide. Replace the SSH secret placeholders. Verify routes and trunks before attaching representative clients.
4. Configure the rectorate DHCP, DNS and web servers and the simulated ISP server. Create all five DHCP pools for each initial block. Attach the wired clients and add the three bridged wireless SSIDs per block. Use a guest laptop to exercise the guest DHCP pool.
5. Run the acceptance tests, including cutting Engineering's primary uplink while passing traffic. Record observed results and save the project locally as a `.pkt`.

The IOS files are drafts for the selected models. The acceptance table records which checks require a Windows Packet Tracer run.
