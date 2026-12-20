# VLAN and Port Plan

## VLANs

| VLAN ID | Name | Purpose | Subnet | Gateway |
| --- | --- | --- | --- | --- |
| 10 | MANAGEMENT | Management department, plus the management addresses of the switches | 10.10.0.160/27 | 10.10.0.161 |
| 20 | HR | HR department and its printer | 10.10.0.96/27 | 10.10.0.97 |
| 30 | FINANCE | Finance department and its printer | 10.10.0.128/27 | 10.10.0.129 |
| 40 | SALES | Sales department, its printer and the staff Wi-Fi | 10.10.0.64/27 | 10.10.0.65 |
| 50 | IT | IT department and the fixed admin workstation | 10.10.0.192/27 | 10.10.0.193 |
| 60 | GUEST | Guest Wi-Fi only | 10.10.0.0/26 | 10.10.0.1 |
| 70 | SERVERS | DNS and web servers | 10.10.0.224/28 | 10.10.0.225 |
| 99 | UNUSED | Native VLAN on every trunk, carries no user traffic | - | - |

VLAN 99 exists so that untagged frames on a trunk never land in a real department VLAN. No access port is assigned to it.

## Trunks

All switch-to-switch links are 802.1Q trunks with VLAN 99 as the native VLAN, and each trunk only carries the VLANs the switch behind it needs.

| Link | Ports | Allowed VLANs | Native VLAN |
| --- | --- | --- | --- |
| CORE-SW1 to ASW-F1 | CORE Gi0/1 - F1 Gi0/1 | 10, 20, 30, 60 | 99 |
| CORE-SW1 to ASW-F2 | CORE Gi0/2 - F2 Gi0/1 | 10, 40, 50 | 99 |
| CORE-SW1 to ASW-SRV | CORE Gi0/3 - SRV Gi0/1 | 10, 70 | 99 |
| CORE-SW1 to EDGE-R1 | CORE Gi0/24 - EDGE Gi0/0 | routed port, no trunk | - |

## CORE-SW1 port map

| Port | Mode | VLAN or address | Connects to |
| --- | --- | --- | --- |
| Gi0/1 | trunk | 10, 20, 30, 60 | ASW-F1 |
| Gi0/2 | trunk | 10, 40, 50 | ASW-F2 |
| Gi0/3 | trunk | 10, 70 | ASW-SRV |
| Gi0/24 | routed | 10.10.0.242/30 | EDGE-R1 Gi0/0 |
| Gi0/4 - Gi0/23 | shutdown | - | spare |

## ASW-F1 port map (floor 1)

| Port | Mode | VLAN | Connects to |
| --- | --- | --- | --- |
| Gi0/1 | trunk | 10, 20, 30, 60 | CORE-SW1 Gi0/1 |
| Gi0/2 | access | 60 | AP-GUEST |
| Fa0/1 - Fa0/8 | access | 10 | Management desks |
| Fa0/9 | access | 20 | HR printer (10.10.0.98) |
| Fa0/10 - Fa0/16 | access | 20 | HR desks |
| Fa0/17 | access | 30 | Finance printer (10.10.0.130) |
| Fa0/18 - Fa0/23 | access | 30 | Finance desks |
| Fa0/24 | access | 30 | spare desk |

## ASW-F2 port map (floor 2)

| Port | Mode | VLAN | Connects to |
| --- | --- | --- | --- |
| Gi0/1 | trunk | 10, 40, 50 | CORE-SW1 Gi0/2 |
| Gi0/2 | access | 40 | AP-STAFF |
| Fa0/1 | access | 40 | Sales printer (10.10.0.66) |
| Fa0/2 - Fa0/12 | access | 40 | Sales desks |
| Fa0/13 | access | 50 | IT admin workstation (10.10.0.196) |
| Fa0/14 - Fa0/24 | access | 50 | IT desks |

## ASW-SRV port map (server room)

| Port | Mode | VLAN | Connects to |
| --- | --- | --- | --- |
| Gi0/1 | trunk | 10, 70 | CORE-SW1 Gi0/3 |
| Fa0/1 | access | 70 | SRV-DNS (10.10.0.226) |
| Fa0/2 | access | 70 | SRV-WEB (10.10.0.227) |
| Fa0/3 - Fa0/24 | shutdown | - | spare |

## Wireless

| Access point | SSID | VLAN | Connects to |
| --- | --- | --- | --- |
| AP-STAFF | COMPANY-STAFF | 40 | ASW-F2 Gi0/2 |
| AP-GUEST | COMPANY-GUEST | 60 | ASW-F1 Gi0/2 |

The guest access point sits on an access port in VLAN 60. Even if someone changes the SSID on the guest AP, the port still puts those clients in the guest VLAN, and the ACL on the core keeps them away from the internal subnets.

Packet Tracer access points carry a single VLAN each. That is why the staff AP is in VLAN 40 rather than a dedicated wireless VLAN: in a production network with a wireless controller, the staff SSID would map to its own VLAN over a trunk to the AP.

## Spanning tree and access ports

- Rapid PVST is enabled on all switches.
- Every access port has PortFast, and BPDU Guard is enabled on access ports so that a looped or rogue switch is shut down instead of breaking the floor.
- Trunk ports never have PortFast.
- Unused ports are administratively shut down.

## Capacity

The two floor switches provide 47 wired desk ports. With 70 employees, the remaining staff work on the staff Wi-Fi, which uses the Sales VLAN pool. If every desk needs a cable, add one more 2960 to each floor and trunk it to the core in the same way.
