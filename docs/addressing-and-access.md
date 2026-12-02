# Addressing and access

The campus uses RFC 1918 space. Reserve one /16 per faculty, `10.10.0.0/16` through `10.50.0.0/16` in steps of ten in the second octet. Reserve `10.60.0.0/16` for the rectorate and `10.254.0.0/16` for routed transit and device loopbacks. For a new faculty, allocate an unused /16 such as `10.70.0.0/16` and an unused VLAN range such as 701–799. Each faculty reserves the first /19 for block A and the next /19 for block B, leaving six further /19s in its /16. Assign subsequent blocks the next free /19 and next free 20-ID slot, avoiding VLAN IDs in use at that distribution switch. Faculty VLANs stay Layer 2–local, so a faculty can also reuse its own VLAN numbering on new distribution domains with unique IP networks.

Within each block the base third octet is 0 for A or 32 for B. VLAN suffixes 1–7 follow the role order in the tables. A /24 DHCP pool offers 200 addresses and a /22 pool offers 968. For the latter, the range spans four third-octet values. Camera and network management IPs are static. Reserve camera addresses .10–.49 per camera subnet and use .10 for the first camera surrogate. The first access switch uses .2 of its management subnet. VLAN 999 is an unused native VLAN with no subnet. The [topology port schedule](topology.md#device-and-port-schedule) lists the /30 transit assignments.

## Block VLANs and scopes

### Engineering (Foundry) A

| Role | VLAN | Subnet | Gateway | DHCP scope (inclusive) |
|---|---:|---|---|---|
| Academic | 101 | 10.10.0.0/24 | 10.10.0.1 | 10.10.0.50–10.10.0.249 |
| Student | 102 | 10.10.4.0/22 | 10.10.4.1 | 10.10.4.50–10.10.7.249 |
| Administrative | 103 | 10.10.8.0/24 | 10.10.8.1 | 10.10.8.50–10.10.8.249 |
| Security | 104 | 10.10.9.0/24 | 10.10.9.1 | 10.10.9.50–10.10.9.249 |
| Guest | 105 | 10.10.12.0/22 | 10.10.12.1 | 10.10.12.50–10.10.15.249 |
| Camera | 106 | 10.10.16.0/24 | 10.10.16.1 | Static |
| Network management | 107 | 10.10.17.0/24 | 10.10.17.1 | Static |

### Engineering (Foundry) B

| Role | VLAN | Subnet | Gateway | DHCP scope (inclusive) |
|---|---:|---|---|---|
| Academic | 121 | 10.10.32.0/24 | 10.10.32.1 | 10.10.32.50–10.10.32.249 |
| Student | 122 | 10.10.36.0/22 | 10.10.36.1 | 10.10.36.50–10.10.39.249 |
| Administrative | 123 | 10.10.40.0/24 | 10.10.40.1 | 10.10.40.50–10.10.40.249 |
| Security | 124 | 10.10.41.0/24 | 10.10.41.1 | 10.10.41.50–10.10.41.249 |
| Guest | 125 | 10.10.44.0/22 | 10.10.44.1 | 10.10.44.50–10.10.47.249 |
| Camera | 126 | 10.10.48.0/24 | 10.10.48.1 | Static |
| Network management | 127 | 10.10.49.0/24 | 10.10.49.1 | Static |

### Natural Sciences (Observatory) A

| Role | VLAN | Subnet | Gateway | DHCP scope (inclusive) |
|---|---:|---|---|---|
| Academic | 201 | 10.20.0.0/24 | 10.20.0.1 | 10.20.0.50–10.20.0.249 |
| Student | 202 | 10.20.4.0/22 | 10.20.4.1 | 10.20.4.50–10.20.7.249 |
| Administrative | 203 | 10.20.8.0/24 | 10.20.8.1 | 10.20.8.50–10.20.8.249 |
| Security | 204 | 10.20.9.0/24 | 10.20.9.1 | 10.20.9.50–10.20.9.249 |
| Guest | 205 | 10.20.12.0/22 | 10.20.12.1 | 10.20.12.50–10.20.15.249 |
| Camera | 206 | 10.20.16.0/24 | 10.20.16.1 | Static |
| Network management | 207 | 10.20.17.0/24 | 10.20.17.1 | Static |

### Natural Sciences (Observatory) B

| Role | VLAN | Subnet | Gateway | DHCP scope (inclusive) |
|---|---:|---|---|---|
| Academic | 221 | 10.20.32.0/24 | 10.20.32.1 | 10.20.32.50–10.20.32.249 |
| Student | 222 | 10.20.36.0/22 | 10.20.36.1 | 10.20.36.50–10.20.39.249 |
| Administrative | 223 | 10.20.40.0/24 | 10.20.40.1 | 10.20.40.50–10.20.40.249 |
| Security | 224 | 10.20.41.0/24 | 10.20.41.1 | 10.20.41.50–10.20.41.249 |
| Guest | 225 | 10.20.44.0/22 | 10.20.44.1 | 10.20.44.50–10.20.47.249 |
| Camera | 226 | 10.20.48.0/24 | 10.20.48.1 | Static |
| Network management | 227 | 10.20.49.0/24 | 10.20.49.1 | Static |

### Health Sciences (Willow) A

| Role | VLAN | Subnet | Gateway | DHCP scope (inclusive) |
|---|---:|---|---|---|
| Academic | 301 | 10.30.0.0/24 | 10.30.0.1 | 10.30.0.50–10.30.0.249 |
| Student | 302 | 10.30.4.0/22 | 10.30.4.1 | 10.30.4.50–10.30.7.249 |
| Administrative | 303 | 10.30.8.0/24 | 10.30.8.1 | 10.30.8.50–10.30.8.249 |
| Security | 304 | 10.30.9.0/24 | 10.30.9.1 | 10.30.9.50–10.30.9.249 |
| Guest | 305 | 10.30.12.0/22 | 10.30.12.1 | 10.30.12.50–10.30.15.249 |
| Camera | 306 | 10.30.16.0/24 | 10.30.16.1 | Static |
| Network management | 307 | 10.30.17.0/24 | 10.30.17.1 | Static |

### Health Sciences (Willow) B

| Role | VLAN | Subnet | Gateway | DHCP scope (inclusive) |
|---|---:|---|---|---|
| Academic | 321 | 10.30.32.0/24 | 10.30.32.1 | 10.30.32.50–10.30.32.249 |
| Student | 322 | 10.30.36.0/22 | 10.30.36.1 | 10.30.36.50–10.30.39.249 |
| Administrative | 323 | 10.30.40.0/24 | 10.30.40.1 | 10.30.40.50–10.30.40.249 |
| Security | 324 | 10.30.41.0/24 | 10.30.41.1 | 10.30.41.50–10.30.41.249 |
| Guest | 325 | 10.30.44.0/22 | 10.30.44.1 | 10.30.44.50–10.30.47.249 |
| Camera | 326 | 10.30.48.0/24 | 10.30.48.1 | Static |
| Network management | 327 | 10.30.49.0/24 | 10.30.49.1 | Static |

### Humanities (Lantern) A

| Role | VLAN | Subnet | Gateway | DHCP scope (inclusive) |
|---|---:|---|---|---|
| Academic | 401 | 10.40.0.0/24 | 10.40.0.1 | 10.40.0.50–10.40.0.249 |
| Student | 402 | 10.40.4.0/22 | 10.40.4.1 | 10.40.4.50–10.40.7.249 |
| Administrative | 403 | 10.40.8.0/24 | 10.40.8.1 | 10.40.8.50–10.40.8.249 |
| Security | 404 | 10.40.9.0/24 | 10.40.9.1 | 10.40.9.50–10.40.9.249 |
| Guest | 405 | 10.40.12.0/22 | 10.40.12.1 | 10.40.12.50–10.40.15.249 |
| Camera | 406 | 10.40.16.0/24 | 10.40.16.1 | Static |
| Network management | 407 | 10.40.17.0/24 | 10.40.17.1 | Static |

### Humanities (Lantern) B

| Role | VLAN | Subnet | Gateway | DHCP scope (inclusive) |
|---|---:|---|---|---|
| Academic | 421 | 10.40.32.0/24 | 10.40.32.1 | 10.40.32.50–10.40.32.249 |
| Student | 422 | 10.40.36.0/22 | 10.40.36.1 | 10.40.36.50–10.40.39.249 |
| Administrative | 423 | 10.40.40.0/24 | 10.40.40.1 | 10.40.40.50–10.40.40.249 |
| Security | 424 | 10.40.41.0/24 | 10.40.41.1 | 10.40.41.50–10.40.41.249 |
| Guest | 425 | 10.40.44.0/22 | 10.40.44.1 | 10.40.44.50–10.40.47.249 |
| Camera | 426 | 10.40.48.0/24 | 10.40.48.1 | Static |
| Network management | 427 | 10.40.49.0/24 | 10.40.49.1 | Static |

### Public Affairs (Forum) A

| Role | VLAN | Subnet | Gateway | DHCP scope (inclusive) |
|---|---:|---|---|---|
| Academic | 501 | 10.50.0.0/24 | 10.50.0.1 | 10.50.0.50–10.50.0.249 |
| Student | 502 | 10.50.4.0/22 | 10.50.4.1 | 10.50.4.50–10.50.7.249 |
| Administrative | 503 | 10.50.8.0/24 | 10.50.8.1 | 10.50.8.50–10.50.8.249 |
| Security | 504 | 10.50.9.0/24 | 10.50.9.1 | 10.50.9.50–10.50.9.249 |
| Guest | 505 | 10.50.12.0/22 | 10.50.12.1 | 10.50.12.50–10.50.15.249 |
| Camera | 506 | 10.50.16.0/24 | 10.50.16.1 | Static |
| Network management | 507 | 10.50.17.0/24 | 10.50.17.1 | Static |

### Public Affairs (Forum) B

| Role | VLAN | Subnet | Gateway | DHCP scope (inclusive) |
|---|---:|---|---|---|
| Academic | 521 | 10.50.32.0/24 | 10.50.32.1 | 10.50.32.50–10.50.32.249 |
| Student | 522 | 10.50.36.0/22 | 10.50.36.1 | 10.50.36.50–10.50.39.249 |
| Administrative | 523 | 10.50.40.0/24 | 10.50.40.1 | 10.50.40.50–10.50.40.249 |
| Security | 524 | 10.50.41.0/24 | 10.50.41.1 | 10.50.41.50–10.50.41.249 |
| Guest | 525 | 10.50.44.0/22 | 10.50.44.1 | 10.50.44.50–10.50.47.249 |
| Camera | 526 | 10.50.48.0/24 | 10.50.48.1 | Static |
| Network management | 527 | 10.50.49.0/24 | 10.50.49.1 | Static |

## Rectorate and ISP

| Purpose | VLAN | Subnet | Gateway | Address assignments |
|---|---:|---|---|---|
| Authorized IT workstations | 601 | 10.60.1.0/24 | 10.60.1.1 | IT-01 .11 and IT-02 .12, static |
| Infrastructure servers | 610 | 10.60.10.0/24 | 10.60.10.1 | DHCP .10, campus DNS .20, static |
| Campus application servers | 620 | 10.60.20.0/24 | 10.60.20.1 | Learn .10, Teach .20, Admin .30, CCTV .40, static |
| Rectorate network management | 630 | 10.60.30.0/24 | 10.60.30.1 | REC-SW .2, static |
| External edge handoff | — | 192.0.2.0/30 | — | ISP .1, EDGE .2, static |
| Simulated internet | — | 198.51.100.0/24 | 198.51.100.1 | PUBLIC .10, static |

Rectorate VLAN gateways are on CORE1. The two external documentation ranges are reserved for this simulation and are not used as private campus ranges.

### Central services

The [Packet Tracer GUI guide](packet-tracer-setup.md) lists the exact fields and values for all fifty campus DHCP pools, static IPs, DNS records and web services.

On DHCP Server-PT, use **Services → DHCP**. For each connected block user VLAN set the start address, mask, gateway and maximum users from the table. Use `255.255.255.0` for /24 and `255.255.252.0` for /22. Set DNS to `10.60.10.20` for academic, student, administrative and security users. Supply `198.51.100.10` to guests. Enable DHCP service and remove or disable any automatically supplied pool if it overlaps the plan and the interface permits it. Add `ip helper-address 10.60.10.10` to the five user SVIs per block. The relay identifies the pool by the receiving SVI address. Verify that Server-PT accepts a /22 and 968 users. If the version caps the pool, use its supported count starting at the same .50 address and record the smaller lab scope in the test results. The infrastructure VLAN uses static addresses and requires no relay.

Turn on DNS at 10.60.10.20 and add A records for the four internal HTTP hosts. Turn on HTTP on each application server and give each landing page a unique title. Configure the campus DNS server address on the two IT PCs and the four application servers. Enable DNS and HTTP on PUBLIC and add only the simulated public record. Verify the services and DHCP client settings locally in the lab.

| A record | Value | DNS service |
|---|---|---|
| learn.northmere.test | 10.60.20.10 | Campus |
| teach.northmere.test | 10.60.20.20 | Campus |
| admin.northmere.test | 10.60.20.30 | Campus |
| cctv.northmere.test | 10.60.20.40 | Campus |
| public.example.test | 198.51.100.10 | Simulated ISP |

## Access matrix

“Allow” means IP reachability for the listed protocol and destination; application authorization is a separate check. “Deny” means no grant from that source role.

| Source role | Learn | Teach | Admin | CCTV monitor | Camera devices | Device management | Simulated internet | Other infrastructure |
|---|---|---|---|---|---|---|---|---|
| Academic staff | HTTP(S) | HTTP(S) | Deny | Deny | Deny | Deny | Deny | DHCP, campus DNS |
| Students | HTTP(S) | Deny | Deny | Deny | Deny | Deny | Deny | DHCP, campus DNS |
| Administrative staff | Deny | Deny | HTTP(S) | Deny | Deny | Deny | Deny | DHCP, campus DNS |
| Security personnel | Deny | Deny | Deny | HTTP(S) | Deny | Deny | Deny | DHCP, campus DNS |
| IT administrators at IT-01/02 | Deny | Deny | Deny | Deny | Deny | SSH, diagnostic ICMP | Deny | Campus DNS, static IPs |
| Guests | Deny | Deny | Deny | Deny | Deny | Deny | Public DNS, HTTP(S) and diagnostic echo to PUBLIC | DHCP only |

### IP-level enforcement

- Apply named inbound extended ACLs on distribution SVIs for academic, student, administrative, security, guest and camera VLANs. Allow DHCP client broadcasts and unicast renewal to the central DHCP host on the five dynamic roles. Then allow only the protocols and host IPs in the matrix, with each ACE matching its own source subnet where the source is known. Finish with an explicit deny. Return traffic from the centralized servers goes out the client SVIs and requires no inbound client-VLAN exception.
- The CCTV server initiates an HTTP request to each camera surrogate at .10 for the initial test. The camera SVI permits TCP responses sourced from port 80 to the CCTV server with the IOS `established` flag check, and blocks camera-initiated access to other destinations. Verify the keyword on the selected image. This is a TCP flag check. In production specify actual recorder protocols, authorize individual camera identities and implement stateful filtering.
- Apply the IT ingress ACL on rectorate VLAN 601. Allow only the two static workstation addresses to campus DNS and to management subnets, campus switch/router loopbacks and transit addresses for SSH and ICMP echo. Every managed IOS device also restricts VTY access to those two source IPs and SSH. Wireless bridge APs and handoffs are console or locally configured in the lab, with no exposed remote management planned. Production AP management belongs on a dedicated management network. Protect the IT VLAN with physical port controls and identity-based network admission.
- Permit guest DNS, HTTP(S) and diagnostic ICMP echo only to PUBLIC. Route guest traffic to EDGE and overload it on EDGE Gi0/2. Guests cannot use campus DNS or reach internal prefixes. The ISP has no campus routes and provides a small controlled public segment for testing.
- Router ACLs apply to routed IPv4. Same-VLAN traffic stays at Layer 2. Use wireless client isolation and switch port isolation in production where same-role peers should also be separated. In production add a stateful edge firewall and ingress/source validation controls. Restrict routing-protocol participation to infrastructure transit links.

### Application accounts

Use institutional identities and per-application authorization. Give students enrollment-based access in Learn, academics instructor privileges in Learn and Teach, administrative staff module-specific roles in Admin, and security operators view-only access in CCTV unless explicitly approved otherwise. Use individually assigned privileged IT accounts for device management and audit those sessions. Guests receive no institutional application account. The Server-PT HTTP pages stand in for applications and test network reachability. Account enforcement, SSO, MFA, application audit and least-privilege grants need separate validation on actual applications.

### Wired and wireless network authentication

| Medium / SSID | Target production design | Initial Packet Tracer wiring |
|---|---|---|
| Wired user ports | 802.1X with EAP-TLS. RADIUS returns the authorized role VLAN based on enrolled identity and policy. Quarantine or close the port on rejection. | Static access VLAN by port |
| Wired cameras | Prefer certificate authentication where supported. Use separately approved MAC-based admission as a restricted exception, with the camera VLAN and recorder-only policy. | Static camera VLAN and IP |
| Northmere-Staff | WPA2-Enterprise or WPA3-Enterprise, EAP-TLS through centralized RADIUS, mapped to academic VLAN | One bridged AP on the block's academic VLAN |
| Northmere-Student | Enterprise Wi-Fi with EAP-TLS, separate student policy mapped to student VLAN | One bridged AP on student VLAN |
| Northmere-Guest | Dedicated guest SSID with client isolation and guest-only ACL. Target sponsored or portal access where appropriate. | One bridged AP on guest VLAN |

In the target design the authenticator is the access switch or AP/controller, the supplicant is the client, and the RADIUS servers sit in the rectorate infrastructure VLAN at reserved static addresses `10.60.10.30` and `10.60.10.31`. Authenticate over UDP 1812 and account over UDP 1813 from authorized management interfaces only. Use certificate validation and protected RADIUS secrets, and verify switch/AP VLAN authorization, RADIUS fallback, rejection and accounting.

For the initial build, use one simple bridge AP per SSID per block and locally configured lab-only WPA2-PSK where supported. Associate one laptop at a time to the intended block AP. Use block-suffixed SSIDs during testing if simulated cells overlap, for example `Northmere-Student-EA`. The AP must bridge to its switch port and provide neither local DHCP nor NAT. Verify support for wireless security settings, client isolation, AAA/RADIUS, switch `dot1x`, EAP-TLS, dynamic VLAN assignment and accounting before treating any as demonstrated. Static per-port VLANs and PSKs exercise segmentation and connectivity only.
