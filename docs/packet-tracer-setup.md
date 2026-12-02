# Packet Tracer setup

Use the wiring and device models from the [topology](topology.md#device-and-port-schedule) and apply the IOS files in the [build order](../README.md#build-on-windows). Work in **Realtime**. Menu labels below use the English Windows interface and can vary by Packet Tracer version. Use the device's **Config → Settings → Display Name** field to label it before entering addresses.

## IOS SSH setup

- Laboratory SSH username `lab-netadmin`
- Laboratory SSH password `labnetadmin`

These credentials are strictly for this isolated, private educational simulation. The password is intentionally weak. Never reuse these credentials in production.

1. On an SSH-managed device, open **CLI** and start at the privileged EXEC prompt (`#`). Apply the IOS file up to `crypto key generate rsa`, stopping before that line. The preceding commands set the hostname, `ip domain-name`, and local SSH account.
2. From global configuration mode (`(config)#`), enter `crypto key generate rsa` by itself. At the Packet Tracer modulus prompt, enter `2048` if supported. If the device or Packet Tracer version rejects 2048-bit keys, enter `1024` as an educational compatibility fallback only and record the size used. Rerun the command if the modulus prompt closed. Wait for successful key generation and for the `(config)#` prompt to return before continuing.
3. Apply the rest of the file starting with `ip ssh version 2`. Back at the privileged EXEC prompt, run `show ip ssh` and confirm SSH is enabled at version 2.0. Run `show crypto key mypubkey rsa`, if supported, to check that an RSA key pair exists. Complete the allowed and denied SSH login checks below before saving the configuration.

For an existing build, update the `username lab-netadmin privilege 15 secret labnetadmin` line from the device console. Keep working SSH RSA keys and run the key generation step only if the device needs a key pair. Run the same SSH verification checks.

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
| CAM-SCI-B | SCI-B Fa0/5 | 10.20.48.10 | 10.20.48.1 | — |
| CAM-MED-A | MED-A Fa0/5 | 10.30.16.10 | 10.30.16.1 | — |
| CAM-MED-B | MED-B Fa0/5 | 10.30.48.10 | 10.30.48.1 | — |
| CAM-HUM-A | HUM-A Fa0/5 | 10.40.16.10 | 10.40.16.1 | — |
| CAM-HUM-B | HUM-B Fa0/5 | 10.40.48.10 | 10.40.48.1 | — |
| CAM-BUS-A | BUS-A Fa0/5 | 10.50.16.10 | 10.50.16.1 | — |
| CAM-BUS-B | BUS-B Fa0/5 | 10.50.48.10 | 10.50.48.1 | — |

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
| SCI-B-ACADEMIC | 10.20.32.1 | 10.60.10.20 | 10.20.32.50 | 255.255.255.0 | 200 |
| SCI-B-STUDENT | 10.20.36.1 | 10.60.10.20 | 10.20.36.50 | 255.255.252.0 | 968 |
| SCI-B-ADMINISTRATIVE | 10.20.40.1 | 10.60.10.20 | 10.20.40.50 | 255.255.255.0 | 200 |
| SCI-B-SECURITY | 10.20.41.1 | 10.60.10.20 | 10.20.41.50 | 255.255.255.0 | 200 |
| SCI-B-GUEST | 10.20.44.1 | 198.51.100.10 | 10.20.44.50 | 255.255.252.0 | 968 |
| MED-A-ACADEMIC | 10.30.0.1 | 10.60.10.20 | 10.30.0.50 | 255.255.255.0 | 200 |
| MED-A-STUDENT | 10.30.4.1 | 10.60.10.20 | 10.30.4.50 | 255.255.252.0 | 968 |
| MED-A-ADMINISTRATIVE | 10.30.8.1 | 10.60.10.20 | 10.30.8.50 | 255.255.255.0 | 200 |
| MED-A-SECURITY | 10.30.9.1 | 10.60.10.20 | 10.30.9.50 | 255.255.255.0 | 200 |
| MED-A-GUEST | 10.30.12.1 | 198.51.100.10 | 10.30.12.50 | 255.255.252.0 | 968 |
| MED-B-ACADEMIC | 10.30.32.1 | 10.60.10.20 | 10.30.32.50 | 255.255.255.0 | 200 |
| MED-B-STUDENT | 10.30.36.1 | 10.60.10.20 | 10.30.36.50 | 255.255.252.0 | 968 |
| MED-B-ADMINISTRATIVE | 10.30.40.1 | 10.60.10.20 | 10.30.40.50 | 255.255.255.0 | 200 |
| MED-B-SECURITY | 10.30.41.1 | 10.60.10.20 | 10.30.41.50 | 255.255.255.0 | 200 |
| MED-B-GUEST | 10.30.44.1 | 198.51.100.10 | 10.30.44.50 | 255.255.252.0 | 968 |
| HUM-A-ACADEMIC | 10.40.0.1 | 10.60.10.20 | 10.40.0.50 | 255.255.255.0 | 200 |
| HUM-A-STUDENT | 10.40.4.1 | 10.60.10.20 | 10.40.4.50 | 255.255.252.0 | 968 |
| HUM-A-ADMINISTRATIVE | 10.40.8.1 | 10.60.10.20 | 10.40.8.50 | 255.255.255.0 | 200 |
| HUM-A-SECURITY | 10.40.9.1 | 10.60.10.20 | 10.40.9.50 | 255.255.255.0 | 200 |
| HUM-A-GUEST | 10.40.12.1 | 198.51.100.10 | 10.40.12.50 | 255.255.252.0 | 968 |
| HUM-B-ACADEMIC | 10.40.32.1 | 10.60.10.20 | 10.40.32.50 | 255.255.255.0 | 200 |
| HUM-B-STUDENT | 10.40.36.1 | 10.60.10.20 | 10.40.36.50 | 255.255.252.0 | 968 |
| HUM-B-ADMINISTRATIVE | 10.40.40.1 | 10.60.10.20 | 10.40.40.50 | 255.255.255.0 | 200 |
| HUM-B-SECURITY | 10.40.41.1 | 10.60.10.20 | 10.40.41.50 | 255.255.255.0 | 200 |
| HUM-B-GUEST | 10.40.44.1 | 198.51.100.10 | 10.40.44.50 | 255.255.252.0 | 968 |
| BUS-A-ACADEMIC | 10.50.0.1 | 10.60.10.20 | 10.50.0.50 | 255.255.255.0 | 200 |
| BUS-A-STUDENT | 10.50.4.1 | 10.60.10.20 | 10.50.4.50 | 255.255.252.0 | 968 |
| BUS-A-ADMINISTRATIVE | 10.50.8.1 | 10.60.10.20 | 10.50.8.50 | 255.255.255.0 | 200 |
| BUS-A-SECURITY | 10.50.9.1 | 10.60.10.20 | 10.50.9.50 | 255.255.255.0 | 200 |
| BUS-A-GUEST | 10.50.12.1 | 198.51.100.10 | 10.50.12.50 | 255.255.252.0 | 968 |
| BUS-B-ACADEMIC | 10.50.32.1 | 10.60.10.20 | 10.50.32.50 | 255.255.255.0 | 200 |
| BUS-B-STUDENT | 10.50.36.1 | 10.60.10.20 | 10.50.36.50 | 255.255.252.0 | 968 |
| BUS-B-ADMINISTRATIVE | 10.50.40.1 | 10.60.10.20 | 10.50.40.50 | 255.255.255.0 | 200 |
| BUS-B-SECURITY | 10.50.41.1 | 10.60.10.20 | 10.50.41.50 | 255.255.255.0 | 200 |
| BUS-B-GUEST | 10.50.44.1 | 198.51.100.10 | 10.50.44.50 | 255.255.252.0 | 968 |

A /22 pool starts at .50 and spans multiple third octets. If the simulator rejects 968 users, reduce only the client count to a supported value and record the deviation. Check that Server-PT can retain all 50 pools. Then test a lease from each pool and compare the received subnet mask, gateway, and DNS to the row. The distribution switch supplies the DHCP relay address for pool selection.

## DNS and web

1. On **DNS → Services → DNS**, switch **DNS Service** to **On**. For the first four rows below, set **Name**, choose **A Record**, enter **Address**, and click **Add**. On **PUBLIC**, use the same screen to add only the last row.

   | DNS server | Name | Type | Address |
   |---|---|---|---|
   | DNS | learn.northmere.test | A Record | 10.60.20.10 |
   | DNS | teach.northmere.test | A Record | 10.60.20.20 |
   | DNS | admin.northmere.test | A Record | 10.60.20.30 |
   | DNS | cctv.northmere.test | A Record | 10.60.20.40 |
   | PUBLIC | public.example.test | A Record | 198.51.100.10 |

2. On Learn, Teach, Admin, CCTV, PUBLIC and all ten camera surrogates, open **Services → HTTP** and set **HTTP → On**. Edit and save `index.html` with a unique page title per host, such as `<h1>Northmere Learn</h1>` or `<h1>CAM-ENG-A</h1>`. HTTP is the acceptance test baseline. HTTPS can be checked separately if the selected simulator supports it.
3. Leave unused services off. The pages are reachability targets for the access matrix. Check accounts, roles and authentication separately on real or dedicated test applications.

## Test clients

- In each block, attach the four PC-PT clients to **Fa0/1–4** in this order: academic, student, administrative and security. On each client choose **Desktop → IP Configuration → DHCP** for **FastEthernet0**. Compare the resulting address, mask, gateway and DNS to that block's pool.
- On an allowed PC, use **Desktop → Web Browser** and open the relevant campus URL, for example `http://learn.northmere.test` from a student PC. Repeat the [allowed and denied checks](test-plan.md#campus-build-checks). On CCTV use its browser to open `http://10.10.16.10`. Use application IPs for deny tests so DNS failure does not mask a missing ACL.
- On both IT-01 and IT-02, open **Desktop → Command Prompt**, run `ssh -l lab-netadmin 10.10.17.2`, and enter `labnetadmin` when prompted. Confirm you reach the IOS prompt, then repeat against the management address of each SSH-enabled device in the build. For the negative management test, temporarily replace IT-02 on REC-SW Fa0/2 with a PC configured for `10.60.1.13/24`, gateway `10.60.1.1`. Confirm SSH to the same target fails, then restore IT-02. This test uses the existing VLAN 601 port.
- On a guest laptop open `http://public.example.test` and perform the guest tests in the test plan. A second guest laptop can use another block's AP to exercise concurrent PAT mappings.

## Wireless

Place three **AccessPoint-PT** devices per block. The default port labels are **Port 0** for the wired side and **Port 1** for the radio. Check the actual labels in **Config → INTERFACE**.

Connect the academic AP to Fa0/6, student AP to Fa0/7, and guest AP to Fa0/8 in every block. In the full build there are 30 APs and 30 block-specific SSIDs.

| Block | Academic SSID (Fa0/6) | Student SSID (Fa0/7) | Guest SSID (Fa0/8) |
|---|---|---|---|
| ENG-A | Northmere-Staff-EA | Northmere-Student-EA | Northmere-Guest-EA |
| ENG-B | Northmere-Staff-EB | Northmere-Student-EB | Northmere-Guest-EB |
| SCI-A | Northmere-Staff-SA | Northmere-Student-SA | Northmere-Guest-SA |
| SCI-B | Northmere-Staff-SB | Northmere-Student-SB | Northmere-Guest-SB |
| MED-A | Northmere-Staff-MED-A | Northmere-Student-MED-A | Northmere-Guest-MED-A |
| MED-B | Northmere-Staff-MED-B | Northmere-Student-MED-B | Northmere-Guest-MED-B |
| HUM-A | Northmere-Staff-HUM-A | Northmere-Student-HUM-A | Northmere-Guest-HUM-A |
| HUM-B | Northmere-Staff-HUM-B | Northmere-Student-HUM-B | Northmere-Guest-HUM-B |
| BUS-A | Northmere-Staff-BUS-A | Northmere-Student-BUS-A | Northmere-Guest-BUS-A |
| BUS-B | Northmere-Staff-BUS-B | Northmere-Student-BUS-B | Northmere-Guest-BUS-B |

1. Use **Connections → Copper Straight-Through** from each AP's wired port to its assigned switch port. Use a bridge AP with DHCP and NAT absent or disabled.
2. In **AP → Config → Port 1**, set **Port Status → On**, enter the SSID in the table, and select **WPA2-PSK** and **AES** if offered. Replace `<LAB_STAFF_PSK>`, `<LAB_STUDENT_PSK>` and `<LAB_GUEST_PSK>` with lab-only keys before entering them. Verify support for WPA2-PSK and AES. Report the feature as pending if the selected AP or client does not implement it.
3. On each Laptop-PT, verify it has a wireless NIC under **Physical**. If required, power down, install a compatible wireless module in the NIC slot, and power up. Use **Desktop → PC Wireless → Connect**, select the intended SSID, choose **Connect**, and enter its PSK. Where the client instead exposes settings under **Config → Wireless0**, enter the same SSID and authentication values there. Open **Desktop → IP Configuration**, select **Wireless0**, and choose **DHCP**.
4. Verify the three role leases in every block and use the assigned DNS and allowed URLs. Check rejection with a wrong PSK where supported. Enterprise Wi-Fi, RADIUS, 802.1X/EAP-TLS, dynamic role assignment, accounting, and client isolation require separate model and simulator verification. See [the target authentication design](addressing-and-access.md#wired-and-wireless-network-authentication).
