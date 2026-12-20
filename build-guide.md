# Build and Verification Guide

Build the lab in this order. Each step ends with something you can check, so a mistake is found on the spot instead of at the end.

## Before you start

- Packet Tracer 8.x.
- Keep `addressing-table.md` and `vlan-plan.md` open while you build.
- Packet Tracer needs a moment after each paste. Wait until the prompt comes back before the next command.

## Step 1: Place the devices

| Device | Packet Tracer model | How many |
| --- | --- | --- |
| ISP-SIM, EDGE-R1 | 2911 | 2 |
| CORE-SW1 | 3560-24PS | 1 |
| ASW-F1, ASW-F2, ASW-SRV | 2960-24TT | 3 |
| AP-STAFF, AP-GUEST | AccessPoint-PT | 2 |
| SRV-DNS, SRV-WEB | Server-PT | 2 |
| Department PCs | PC-PT | at least 2 per VLAN |
| Printers | Printer-PT | 3 |

Name every device exactly as it appears in the tables, so the configuration files match the cabling.

## Step 2: Cable the topology

| From | Port | To | Port | Cable |
| --- | --- | --- | --- | --- |
| ISP-SIM | Gi0/0 | EDGE-R1 | Gi0/1 | Copper straight-through |
| EDGE-R1 | Gi0/0 | CORE-SW1 | Gi0/24 | Copper straight-through |
| CORE-SW1 | Gi0/1 | ASW-F1 | Gi0/1 | Copper cross-over (trunk) |
| CORE-SW1 | Gi0/2 | ASW-F2 | Gi0/1 | Copper cross-over (trunk) |
| CORE-SW1 | Gi0/3 | ASW-SRV | Gi0/1 | Copper cross-over (trunk) |
| ASW-F1 | Gi0/2 | AP-GUEST | Port 0 | Copper straight-through |
| ASW-F2 | Gi0/2 | AP-STAFF | Port 0 | Copper straight-through |
| ASW-SRV | Fa0/1 | SRV-DNS | FastEthernet0 | Copper straight-through |
| ASW-SRV | Fa0/2 | SRV-WEB | FastEthernet0 | Copper straight-through |
| ASW-F1 | Fa0/1 - Fa0/23 | Department PCs and printers | Fa0 | Copper straight-through |
| ASW-F2 | Fa0/1 - Fa0/24 | Department PCs and printer | Fa0 | Copper straight-through |

Packet Tracer picks the cable type for most links; if a trunk comes up amber, check that it is a cross-over between the two switches.

## Step 3: Configure the core

1. Open CORE-SW1, go to the CLI, answer `no` to the initial dialog, then `enable` and `configure terminal`.
2. Paste `configs/CORE-SW1.cfg`.
3. Save with `write memory`.
4. Check: `show ip interface brief` lists Vlan10, Vlan20, Vlan30, Vlan40, Vlan50, Vlan60, Vlan70 and GigabitEthernet0/24 as up and up, and `show vlan brief` lists VLANs 10, 20, 30, 40, 50, 60, 70 and 99.

## Step 4: Configure the edge router

1. Open EDGE-R1, enter `enable` then `configure terminal`.
2. Paste `configs/EDGE-R1.cfg`.
3. Save with `write memory`.
4. Check: `show ip interface brief` shows Gi0/0 up with 10.10.0.241 and Gi0/1 up with 203.0.113.2, and `show ip route` shows a default route through 203.0.113.1.

## Step 5: Configure the simulated internet

1. Paste `configs/ISP-SIM.cfg` into ISP-SIM.
2. Check: from ISP-SIM, `ping 203.0.113.2` succeeds.

## Step 6: Configure the access switches

1. Paste `configs/ASW-F1.cfg` into ASW-F1, `configs/ASW-F2.cfg` into ASW-F2 and `configs/ASW-SRV.cfg` into ASW-SRV.
2. On each switch run `write memory`.
3. Check on each switch: `show interfaces trunk` lists the uplink as trunking with the expected allowed VLANs, and `show vlan brief` shows the access ports in the right VLANs.
4. Check from CORE-SW1: `ping 10.10.0.162`, `ping 10.10.0.163` and `ping 10.10.0.164` all succeed. That proves the trunks and the management SVIs.

## Step 7: Configure the access points

1. Click AP-STAFF, open the Config tab, set the SSID to `COMPANY-STAFF`, and set the management address to 10.10.0.67 with mask 255.255.255.224 and gateway 10.10.0.65.
2. Click AP-GUEST, set the SSID to `COMPANY-GUEST`, and set the management address to 10.10.0.2 with mask 255.255.255.192 and gateway 10.10.0.1.
3. Add a laptop with a wireless module, connect it to each SSID, and confirm it receives an address from the right pool.

## Step 8: Configure the servers

Follow `configs/server-services.md`:
1. SRV-DNS: static address 10.10.0.226, mask 255.255.255.240, gateway 10.10.0.225, with DNS records for the internal names.
2. SRV-WEB: static address 10.10.0.227, mask 255.255.255.240, gateway 10.10.0.225, HTTP service on.

## Step 9: Set the end devices

- Department PCs: set them to DHCP. They should receive an address from the pool of their VLAN.
- Printers and the IT admin PC: set the static addresses from `addressing-table.md`.

## Verification tests

Run these in order. Each one proves a specific part of the design.

| # | Test | Where to run it | Expected result |
| --- | --- | --- | --- |
| 1 | `show ip interface brief` | CORE-SW1 | All SVIs and Gi0/24 up/up |
| 2 | `show interfaces trunk` | CORE-SW1, ASW-F1, ASW-F2, ASW-SRV | Each uplink trunking, correct allowed VLAN list, native VLAN 99 |
| 3 | `ipconfig /renew` then `ipconfig` | One PC in each staff VLAN | Address from that VLAN's pool, correct gateway and DNS |
| 4 | Ping the gateway | Each PC | Gateway replies |
| 5 | Ping across VLANs: Sales PC to HR PC | Sales PC | Replies, proving inter-VLAN routing on the core |
| 6 | `show ip dhcp binding` | CORE-SW1 | One binding per leased PC, in the right pool |
| 7 | Ping 10.10.0.227 and open `http://10.10.0.227` | A staff PC | The web page loads, proving the server VLAN is reachable |
| 8 | Ping 8.8.8.8 | A staff PC | Replies, proving the default route and NAT |
| 9 | `show ip nat translations` | EDGE-R1 | An entry for the staff PC, translated to 203.0.113.2 |
| 10 | Guest isolation: from a guest laptop ping 10.10.0.227, then ping 8.8.8.8 | Guest laptop | The internal ping fails, the internet ping works |
| 11 | `show access-lists GUEST-IN` | CORE-SW1 | Match counters increase on the deny line for the guest test |
| 12 | `show spanning-tree` | ASW-F1 | CORE-SW1 is root, access ports are forwarding with PortFast |

If test 5 fails, check that `ip routing` is enabled on CORE-SW1 and that the PC gateways match the SVI addresses. If test 8 fails, check the default route on the core, the return route on the edge router and the NAT ACL.

## Troubleshooting notes

- **Trunk stays down:** on the 3560 the trunk needs `switchport trunk encapsulation dot1q` before `switchport mode trunk`. The access switches only support dot1q and do not need it.
- **PC gets a 169.254 address:** the VLAN is missing from the trunk, or the DHCP pool is missing. Check `show vlan brief` and `show ip dhcp pool`.
- **Guest can reach internal hosts:** confirm the ACL is applied to `interface Vlan60` with `ip access-group GUEST-IN in`, not on the trunk.
- **NAT not translating:** confirm `ip nat inside` on Gi0/0, `ip nat outside` on Gi0/1, and that the NAT ACL covers 10.10.0.0/24.
