# Packet Tracer GUI setup

Use the wiring and device models from the [topology](topology.md#device-and-port-schedule) and apply the IOS files in the [build order](../README.md#build-on-windows). Work in **Realtime**. Menu labels below use the English Windows interface and can vary by Packet Tracer version. Use the device's **Config → Settings → Display Name** field to label it before entering addresses.

## Static endpoints

On each Server-PT and the two IT PCs, open **Desktop → IP Configuration**. Select **FastEthernet0** if an interface selector is shown, then choose **Static** and enter **IPv4 Address**, **Subnet Mask**, **Default Gateway**, and **DNS Server**. All rows use mask `255.255.255.0`. A dash means leave DNS unset. Verify all physical ports against the topology.

| Device | Wire to | IPv4 address | Default gateway | DNS server |
|---|---|---|---|---|
| IT-01 | REC-SW Fa0/1 | 10.60.1.11 | 10.60.1.1 | 10.60.10.20 |
| IT-02 | REC-SW Fa0/2 | 10.60.1.12 | 10.60.1.1 | 10.60.10.20 |
| DHCP | REC-SW Fa0/3 | 10.60.10.10 | 10.60.10.1 | — |
| DNS | REC-SW Fa0/4 | 10.60.10.20 | 10.60.10.1 | — |
| Learn | REC-SW Fa0/5 | 10.60.20.10 | 10.60.20.1 | 10.60.10.20 |
| Teach | REC-SW Fa0/6 | 10.60.20.20 | 10.60.20.1 | 10.60.10.20 |
| Admin | REC-SW Fa0/7 | 10.60.20.30 | 10.60.20.1 | 10.60.10.20 |
| CCTV | REC-SW Fa0/8 | 10.60.20.40 | 10.60.20.1 | 10.60.10.20 |
| PUBLIC | ISP Gi0/1 | 198.51.100.10 | 198.51.100.1 | — |
| CAM-ENG-A | ENG-A Fa0/5 | 10.10.16.10 | 10.10.16.1 | — |
| CAM-ENG-B | ENG-B Fa0/5 | 10.10.48.10 | 10.10.48.1 | — |
| CAM-SCI-A | SCI-A Fa0/5 | 10.20.16.10 | 10.20.16.1 | — |

If a static endpoint shows a down Ethernet port, check the cable and **Config → FastEthernet0 → Port Status**.

## Central DHCP

On **DHCP → Services → DHCP**, select **FastEthernet0** if prompted and set **Service → On**. For each row, fill **Pool Name**, **Default Gateway**, **DNS Server**, **Start IP Address**, **Subnet Mask** and **Maximum Number of Users**, then click **Add**. Leave optional TFTP and WLC values at their defaults. Inspect any pre-existing default pool and remove it if it overlaps a listed subnet and your version allows removal. Turn off DHCP service on all other Server-PT devices.

| Pool Name | Default Gateway | DNS Server | Start IP Address | Subnet Mask | Maximum Number of Users |
|---|---|---|---|---|---:|
| ENG-A-ACADEMIC | 10.10.0.1 | 10.60.10.20 | 10.10.0.50 | 255.255.255.0 | 200 |
| ENG-A-STUDENT | 10.10.4.1 | 10.60.10.20 | 10.10.4.50 | 255.255.252.0 | 968 |
| ENG-A-ADMINISTRATIVE | 10.10.8.1 | 10.60.10.20 | 10.10.8.50 | 255.255.255.0 | 200 |
| ENG-A-SECURITY | 10.10.9.1 | 10.60.10.20 | 10.10.9.50 | 255.255.255.0 | 200 |
| ENG-A-GUEST | 10.10.12.1 | 198.51.100.10 | 10.10.12.50 | 255.255.252.0 | 968 |
| ENG-B-ACADEMIC | 10.10.32.1 | 10.60.10.20 | 10.10.32.50 | 255.255.255.0 | 200 |
| ENG-B-STUDENT | 10.10.36.1 | 10.60.10.20 | 10.10.36.50 | 255.255.252.0 | 968 |
| ENG-B-ADMINISTRATIVE | 10.10.40.1 | 10.60.10.20 | 10.10.40.50 | 255.255.255.0 | 200 |
| ENG-B-SECURITY | 10.10.41.1 | 10.60.10.20 | 10.10.41.50 | 255.255.255.0 | 200 |
| ENG-B-GUEST | 10.10.44.1 | 198.51.100.10 | 10.10.44.50 | 255.255.252.0 | 968 |
| SCI-A-ACADEMIC | 10.20.0.1 | 10.60.10.20 | 10.20.0.50 | 255.255.255.0 | 200 |
| SCI-A-STUDENT | 10.20.4.1 | 10.60.10.20 | 10.20.4.50 | 255.255.252.0 | 968 |
| SCI-A-ADMINISTRATIVE | 10.20.8.1 | 10.60.10.20 | 10.20.8.50 | 255.255.255.0 | 200 |
| SCI-A-SECURITY | 10.20.9.1 | 10.60.10.20 | 10.20.9.50 | 255.255.255.0 | 200 |
| SCI-A-GUEST | 10.20.12.1 | 198.51.100.10 | 10.20.12.50 | 255.255.252.0 | 968 |

A /22 pool starts at .50 and spans multiple third octets. If the simulator rejects 968 users, reduce only the client count to a supported value and record the deviation. Test a lease and compare the received subnet mask, gateway, and DNS to the row. The distribution switch supplies the DHCP relay address for pool selection.

## DNS and web

1. On **DNS → Services → DNS**, switch **DNS Service** to **On**. For the first four rows below, set **Name**, choose **A Record**, enter **Address**, and click **Add**. On **PUBLIC**, use the same screen to add only the last row.

   | DNS server | Name | Type | Address |
   |---|---|---|---|
   | DNS | learn.northmere.test | A Record | 10.60.20.10 |
   | DNS | teach.northmere.test | A Record | 10.60.20.20 |
   | DNS | admin.northmere.test | A Record | 10.60.20.30 |
   | DNS | cctv.northmere.test | A Record | 10.60.20.40 |
   | PUBLIC | public.example.test | A Record | 198.51.100.10 |

2. On Learn, Teach, Admin, CCTV, PUBLIC and the three camera surrogates, open **Services → HTTP** and set **HTTP → On**. Edit and save `index.html` with a unique page title per host, such as `<h1>Northmere Learn</h1>` or `<h1>CAM-ENG-A</h1>`. HTTP is the acceptance test baseline. HTTPS can be checked separately if the selected simulator supports it.
3. Leave unused services off. The pages are reachability targets for the access matrix. Check accounts, roles and authentication separately on real or dedicated test applications.

## Test clients

- In each block, attach the four PC-PT clients to **Fa0/1–4** in this order: academic, student, administrative and security. On each client choose **Desktop → IP Configuration → DHCP** for **FastEthernet0**. Compare the resulting address, mask, gateway and DNS to that block's pool.
- On an allowed PC, use **Desktop → Web Browser** and open the relevant campus URL, for example `http://learn.northmere.test` from a student PC. Repeat the [allowed and denied checks](test-plan.md#initial-build-checks). On CCTV use its browser to open `http://10.10.16.10`. Use application IPs for deny tests so DNS failure does not mask a missing ACL.
- On IT-01/02 use **Desktop → Command Prompt** and run `ssh -l lab-netadmin 10.10.17.2` with the device's replacement lab secret. For the negative management test, temporarily replace IT-02 on REC-SW Fa0/2 with a PC configured for `10.60.1.13/24`, gateway `10.60.1.1`. Restore IT-02 afterward. This test uses the existing VLAN 601 port.
- On a guest laptop open `http://public.example.test` and perform the guest tests in the test plan. A second guest laptop can use another block's AP to exercise concurrent PAT mappings.

## Wireless

Place three **AccessPoint-PT** devices per block. The default port labels are **Port 0** for the wired side and **Port 1** for the radio. Check the actual labels in **Config → INTERFACE**.

| Role | Block switch port | ENG-A SSID | ENG-B SSID | SCI-A SSID |
|---|---|---|---|---|
| Academic | Fa0/6 | Northmere-Staff-EA | Northmere-Staff-EB | Northmere-Staff-SA |
| Student | Fa0/7 | Northmere-Student-EA | Northmere-Student-EB | Northmere-Student-SA |
| Guest | Fa0/8 | Northmere-Guest-EA | Northmere-Guest-EB | Northmere-Guest-SA |

1. Use **Connections → Copper Straight-Through** from each AP's wired port to its assigned switch port. Use a bridge AP with DHCP and NAT absent or disabled.
2. In **AP → Config → Port 1**, set **Port Status → On**, enter the SSID in the table, and select **WPA2-PSK** and **AES** if offered. Replace `<LAB_STAFF_PSK>`, `<LAB_STUDENT_PSK>` and `<LAB_GUEST_PSK>` with lab-only keys before entering them. Verify support for WPA2-PSK and AES. Report the feature as pending if the selected AP or client does not implement it.
3. On each Laptop-PT, verify it has a wireless NIC under **Physical**. If required, power down, install a compatible wireless module in the NIC slot, and power up. Use **Desktop → PC Wireless → Connect**, select the intended SSID, choose **Connect**, and enter its PSK. Where the client instead exposes settings under **Config → Wireless0**, enter the same SSID and authentication values there. Open **Desktop → IP Configuration**, select **Wireless0**, and choose **DHCP**.
4. Verify the three role leases in every block and use the assigned DNS and allowed URLs. Check rejection with a wrong PSK where supported. Enterprise Wi-Fi, RADIUS, 802.1X/EAP-TLS, dynamic role assignment, accounting, and client isolation require separate model and simulator verification. See [the target authentication design](addressing-and-access.md#wired-and-wireless-network-authentication).
