# IP Addressing Plan

All addresses come from one block: **10.10.0.0/24**, split with VLSM. The largest subnet gets the first block, then each smaller subnet follows, so no space is wasted.

## VLSM allocation

| Block | Size | Assigned to |
| --- | --- | --- |
| 10.10.0.0 - 10.10.0.63 | /26 | Guest Wi-Fi (VLAN 60) |
| 10.10.0.64 - 10.10.0.95 | /27 | Sales (VLAN 40) |
| 10.10.0.96 - 10.10.0.127 | /27 | HR (VLAN 20) |
| 10.10.0.128 - 10.10.0.159 | /27 | Finance (VLAN 30) |
| 10.10.0.160 - 10.10.0.191 | /27 | Management (VLAN 10) |
| 10.10.0.192 - 10.10.0.223 | /27 | IT (VLAN 50) |
| 10.10.0.224 - 10.10.0.239 | /28 | Servers (VLAN 70) |
| 10.10.0.240 - 10.10.0.243 | /30 | CORE-SW1 to EDGE-R1 link |
| 10.10.0.244 - 10.10.0.247 | /30 | Reserved for a second router link |
| 10.10.0.248 - 10.10.0.255 | /29 | Reserved for future use |

## Subnet table

| VLAN | Name | Subnet | Mask | Gateway | Usable host range | Broadcast | Hosts available |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 10 | Management | 10.10.0.160/27 | 255.255.255.224 | 10.10.0.161 | 10.10.0.162 - 10.10.0.190 | 10.10.0.191 | 30 |
| 20 | HR | 10.10.0.96/27 | 255.255.255.224 | 10.10.0.97 | 10.10.0.98 - 10.10.0.126 | 10.10.0.127 | 30 |
| 30 | Finance | 10.10.0.128/27 | 255.255.255.224 | 10.10.0.129 | 10.10.0.130 - 10.10.0.158 | 10.10.0.159 | 30 |
| 40 | Sales | 10.10.0.64/27 | 255.255.255.224 | 10.10.0.65 | 10.10.0.66 - 10.10.0.94 | 10.10.0.95 | 30 |
| 50 | IT | 10.10.0.192/27 | 255.255.255.224 | 10.10.0.193 | 10.10.0.194 - 10.10.0.222 | 10.10.0.223 | 30 |
| 60 | Guest | 10.10.0.0/26 | 255.255.255.192 | 10.10.0.1 | 10.10.0.2 - 10.10.0.62 | 10.10.0.63 | 62 |
| 70 | Servers | 10.10.0.224/28 | 255.255.255.240 | 10.10.0.225 | 10.10.0.226 - 10.10.0.238 | 10.10.0.239 | 14 |
| - | Core to edge link | 10.10.0.240/30 | 255.255.255.252 | - | 10.10.0.241 - 10.10.0.242 | 10.10.0.243 | 2 |

The 70 employees fit comfortably: the five staff VLANs hold 150 usable addresses together, and the guest network holds 62.

## Static addresses (infrastructure)

Everything that must always answer at the same address is configured by hand. The DHCP excluded ranges are built around these addresses.

| Device | Address | VLAN | Notes |
| --- | --- | --- | --- |
| CORE-SW1 | 10.10.0.161 | 10 | Gateway of VLAN 10, management address of the core |
| ASW-F1 | 10.10.0.162 | 10 | Switch management address |
| ASW-F2 | 10.10.0.163 | 10 | Switch management address |
| ASW-SRV | 10.10.0.164 | 10 | Switch management address |
| AP-STAFF | 10.10.0.67 | 40 | Staff access point |
| AP-GUEST | 10.10.0.2 | 60 | Guest access point |
| HR printer | 10.10.0.98 | 20 | Printer, port Fa0/9 on ASW-F1 |
| Finance printer | 10.10.0.130 | 30 | Printer, port Fa0/17 on ASW-F1 |
| Sales printer | 10.10.0.66 | 40 | Printer, port Fa0/1 on ASW-F2 |
| IT admin PC | 10.10.0.196 | 50 | Fixed workstation, port Fa0/13 on ASW-F2 |
| SRV-DNS | 10.10.0.226 | 70 | DNS server |
| SRV-WEB | 10.10.0.227 | 70 | Internal web server |
| CORE-SW1 (routed port) | 10.10.0.242 | - | Link to the edge router |
| EDGE-R1 (inside) | 10.10.0.241 | - | Link to the core |
| EDGE-R1 (outside) | 203.0.113.2 | - | WAN link to the ISP |
| ISP-SIM | 203.0.113.1 | - | Simulated ISP, loopback 8.8.8.8/32 |

## DHCP scopes and excluded addresses

DHCP runs on CORE-SW1. Each staff and guest VLAN has one pool, and each pool excludes the addresses that are already used by infrastructure.

| Pool | Network | Default gateway | DNS server | Excluded addresses | Leased range |
| --- | --- | --- | --- | --- | --- |
| MANAGEMENT | 10.10.0.160/27 | 10.10.0.161 | 10.10.0.226 | 10.10.0.161 - 10.10.0.169 | 10.10.0.170 - 10.10.0.190 |
| HR | 10.10.0.96/27 | 10.10.0.97 | 10.10.0.226 | 10.10.0.97 - 10.10.0.99 | 10.10.0.100 - 10.10.0.126 |
| FINANCE | 10.10.0.128/27 | 10.10.0.129 | 10.10.0.226 | 10.10.0.129 - 10.10.0.131 | 10.10.0.132 - 10.10.0.158 |
| SALES | 10.10.0.64/27 | 10.10.0.65 | 10.10.0.226 | 10.10.0.65 - 10.10.0.67 | 10.10.0.68 - 10.10.0.94 |
| IT | 10.10.0.192/27 | 10.10.0.193 | 10.10.0.226 | 10.10.0.193 - 10.10.0.199 | 10.10.0.200 - 10.10.0.222 |
| GUEST | 10.10.0.0/26 | 10.10.0.1 | 8.8.8.8 | 10.10.0.1 - 10.10.0.9 | 10.10.0.10 - 10.10.0.62 |

The server VLAN has no DHCP pool. The two servers are configured by hand, which is what you want for anything that other devices depend on.

Guest clients are given 8.8.8.8 as their DNS server on purpose: the internal DNS server sits behind the guest ACL and guests are not allowed to reach it.

## Why VLSM here

Without VLSM, every one of the six departments and the guest network would take a full /24, which is 256 addresses each and 1792 addresses for 132 devices. With VLSM the whole company fits inside a single /24, the plan still leaves room to double most departments, and the routing table on the core stays short: seven connected networks plus one default route.
