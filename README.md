# Company Network Lab (Cisco Packet Tracer)

A complete design package for a small company network: 70 employees, six departments, two office floors, a server room, staff and guest Wi-Fi, and an internet edge with NAT.

The lab is built for **Cisco Packet Tracer**. It is written so that someone can open Packet Tracer, place the devices listed below, paste the configuration files, and end up with a working network that can be tested.

## What is in this repository

| Item | What it is |
| --- | --- |
| `diagrams/network-diagram.png` | The topology: devices, links, VLANs and subnets |
| `addressing-table.md` | The VLSM addressing plan, every subnet, gateway, usable range and VLAN ID |
| `vlan-plan.md` | VLAN list, port assignments per switch, trunk and access port plan |
| `build-guide.md` | The order to build the lab in, and the tests that prove it works |
| `configs/` | One configuration file per device, ready to paste |
| `configs/server-services.md` | The DNS and web server settings that are done in the Packet Tracer GUI |

**There is no `.pkt` file here.** Packet Tracer files are binary and are created inside the application, so this repository does not pretend to ship one. Everything needed to build the lab is in the files above.

## The scenario

A company has 70 employees in one building on two floors. Each floor has its own access switch. The server room holds a DNS server and an internal web server. Staff have Wi-Fi on their floor, visitors get a separate guest Wi-Fi that may reach the internet but nothing inside the company. The company connects to the internet through a single ISP link, and all internal addresses are private, so the edge router performs NAT.

Departments and headcount used for sizing:

| Department | Staff | Growth allowance |
| --- | --- | --- |
| Management | 10 | up to 30 |
| HR | 12 | up to 30 |
| Finance | 12 | up to 30 |
| Sales | 25 | up to 30 |
| IT | 10 | up to 30 |
| Guests (Wi-Fi) | up to 40 devices | up to 62 |

## Topology

![Network diagram](diagrams/network-diagram.png)

## Design summary

- **Access layer:** three Catalyst 2960 switches. ASW-F1 for floor 1 (Management, HR, Finance), ASW-F2 for floor 2 (Sales, IT), ASW-SRV for the server room.
- **Distribution and core:** one Catalyst 3560 layer 3 switch, CORE-SW1. It holds the default gateway for every VLAN, runs the DHCP server for the staff and guest networks, and filters guest traffic with an ACL.
- **Inter-VLAN routing:** switched virtual interfaces on CORE-SW1 with `ip routing` enabled.
- **Wireless:** two access points, one for staff (VLAN 40) and one for guests (VLAN 60). The guest AP is deliberately kept in the guest VLAN.
- **Servers:** SRV-DNS at 10.10.0.226 provides DNS, SRV-WEB at 10.10.0.227 serves HTTP, both in VLAN 70.
- **Edge:** EDGE-R1 (Cisco 2911) with NAT overload to the ISP. A simulated internet router, ISP-SIM, gives the lab something to ping and browse to.
- **Addressing:** VLSM inside 10.10.0.0/24, from a /26 for the guest network down to a /30 for the router link.
- **DHCP:** pools on CORE-SW1 with excluded ranges for gateways, printers, access points, switches and servers. Infrastructure addresses are static.

## Devices

| Device | Model | Role |
| --- | --- | --- |
| ISP-SIM | 2911 | Simulated internet, loopback 8.8.8.8 |
| EDGE-R1 | 2911 | Internet edge, NAT overload, default route |
| CORE-SW1 | 3560-24PS | Layer 3 core, inter-VLAN routing, DHCP, guest ACL |
| ASW-F1 | 2960-24TT | Floor 1 access switch |
| ASW-F2 | 2960-24TT | Floor 2 access switch |
| ASW-SRV | 2960-24TT | Server room access switch |
| AP-STAFF | AccessPoint-PT | Staff Wi-Fi, VLAN 40 |
| AP-GUEST | AccessPoint-PT | Guest Wi-Fi, VLAN 60 |
| SRV-DNS | Server-PT | DNS for the internal network |
| SRV-WEB | Server-PT | Internal web server |
| PCs and printers | PC-PT, Printer-PT | End devices per department |

## How to use it

1. Read `addressing-table.md` and `vlan-plan.md` so the addresses and ports make sense before you build.
2. Follow `build-guide.md` in order. It lists what to place, what to cable and what to configure at each step.
3. Paste the files in `configs/` into the matching devices. Each file is a full configuration, written to be pasted in global configuration mode.
4. Run the verification tests at the end of the build guide.

## Notes and limits

- This is a lab design for learning and for demonstrating configuration work. It is not a production deployment: the passwords in the config files are placeholders and must be changed anywhere real.
- The addressing plan uses RFC 1918 space and documentation ranges (203.0.113.0/30 for the WAN link).
- Packet Tracer's access points carry one VLAN each, so the staff AP is placed in VLAN 40. In production the staff SSID would map to its own VLAN on a controller-based access point.
- Everything here was written for Packet Tracer 8.x on Windows, and the configurations use standard Cisco IOS syntax that also runs on real 2960 and 3560 hardware.
