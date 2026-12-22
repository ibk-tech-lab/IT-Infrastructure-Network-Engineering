# Small Business Enterprise Network (Cisco Packet Tracer)

A small enterprise network lab for practising VLAN segmentation, 802.1Q trunking, router-on-a-stick, DHCP, internal DNS/HTTP, access control, switch hardening, and network verification.

> Status note: The supplied archive contains 52 PNG screenshots. It does not contain the original Packet Tracer .pkt source file. End-to-end test results have not yet been supplied, so this repository documents the lab build and its verification plan without claiming that every test passed.

## Objectives
- Segment departments and infrastructure using VLANs.
- Configure 802.1Q trunks between router and switches.
- Implement inter-VLAN routing using router-on-a-stick.
- Provide IPv4 addressing through DHCP on R1.
- Host internal DNS and HTTP services on SERVER1.
- Apply an extended ACL to restrict Sales-to-Administration traffic.
- Configure switch port security, SSH, and unused-port shutdown.
- Document implementation and verification evidence.

## Devices and topology
- 1 Cisco 2911 router: R1
- 2 Cisco 2960-24TT switches: SW1 and SW2
- 7 end-user PCs and 1 server: SERVER1
- R1 G0/0 to SW1 G0/1: 802.1Q trunk
- SW1 G0/2 to SW2 G0/1: 802.1Q trunk

### Cable types
- Router to switch: Copper straight-through.
- Switch to switch: Copper crossover (straight-through may also work where Auto-MDIX is supported).
- Switch to PC/server: Copper straight-through.
- Console access: Console cable, RS-232 to Console.

## VLAN and IPv4 plan
| VLAN | Name | Subnet | Gateway | Purpose |
|---:|---|---|---|---|
| 10 | ADMIN | 192.168.10.0/24 | 192.168.10.1 | Administration |
| 20 | SALES | 192.168.20.0/24 | 192.168.20.1 | Sales |
| 30 | IT | 192.168.30.0/24 | 192.168.30.1 | IT users |
| 40 | SERVERS | 192.168.40.0/24 | 192.168.40.1 | Internal services |
| 99 | MANAGEMENT | 192.168.99.0/24 | 192.168.99.1 | Network management |
| 999 | NATIVE | No IP | — | Native VLAN on trunks |

## End-device port assignments
| Device | Switch port | VLAN |
|---|---|---:|
| ADMIN-PC | SW1 Fa0/1 | 10 |
| ADMIN-PC2 | SW1 Fa0/2 | 10 |
| SALES-PC | SW1 Fa0/3 | 20 |
| SALES-PC2 | SW1 Fa0/4 | 20 |
| IT-PC | SW1 Fa0/5 | 30 |
| IT-PC2 | SW2 Fa0/1 | 30 |
| MGMT-PC | SW2 Fa0/2 | 99 |
| SERVER1 | SW2 Fa0/3 | 40 |

## Services
- DHCP pools on R1 for VLANs 10, 20, 30, 40 and 99. Addresses .1 through .20 are excluded in each subnet.
- SERVER1 static address: 192.168.40.10/24; gateway 192.168.40.1; DNS 192.168.40.10.
- DNS A record: www.smallbiz.local points to 192.168.40.10.
- HTTP service enabled on SERVER1; intended test URL: http://www.smallbiz.local.

## Security controls
- Extended ACL SALES_SECURITY is applied inbound on R1 G0/0.20.
- The ACL denies traffic from Sales subnet 192.168.20.0/24 to Admin subnet 192.168.10.0/24, then permits other IP traffic.
- Sticky MAC port security is configured on user-facing access ports.
- SSH version 2 is configured on the switches.
- Unused switch ports are shut down only where they are not connected to active devices.

Important: The documented ACL blocks Sales-to-Admin only; it does not block Admin-to-Sales. Its final permit-ip rule also allows other Sales traffic, including server traffic. This is a basic directional segmentation exercise, not a complete firewall policy.

## Project documentation
- CONFIGURATION.md — configuration reference and example commands.
- VALIDATION.md — test plan and troubleshooting checklist.
- evidence/README.md — instructions for organizing screenshots and source files.

## Useful verification commands
On R1: show ip interface brief; show ip route; show ip dhcp pool; show ip dhcp binding; show access-lists.
On switches: show vlan brief; show interfaces trunk; show port-security; show ip ssh.
On clients: ipconfig, then ping the local gateway and server; test DNS resolution and HTTP in the browser.

## Remaining evidence to add
1. Add the original Cisco Packet Tracer .pkt file.
2. Record client DHCP leases and gateway reachability.
3. Record inter-VLAN and server connectivity.
4. Record DNS resolution and HTTP access.
5. Record Sales-to-Admin deny and Sales-to-server allow tests.
6. Confirm switch management SVIs and SSH access from VLAN 99.

## Skills demonstrated
Cisco Packet Tracer · VLANs · 802.1Q trunking · Router-on-a-stick · IPv4 subnetting · DHCP · DNS · HTTP · Extended ACLs · Port security · SSH · Network troubleshooting · Technical documentation