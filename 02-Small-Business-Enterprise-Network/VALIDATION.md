# Validation and Troubleshooting Checklist

Use this checklist to collect objective evidence. Do not mark a test passed until its result has been observed.

## A. Layer 1 and Layer 2
| Check | Command or action | Expected result |
|---|---|---|
| Physical links | Inspect Packet Tracer topology | Correct links and green indicators after convergence |
| VLAN database | show vlan brief on both switches | VLANs 10, 20, 30, 40, 99 and 999 exist |
| Access ports | show vlan brief | End-device ports belong to intended VLANs |
| Trunks | show interfaces trunk | SW1 G0/1, SW1 G0/2 and SW2 G0/1 trunk; native 999; allowed VLANs present |
| Native VLAN | Check both ends of SW1-SW2 | Native VLAN matches (999) |

## B. Router and DHCP
On R1, run:

    show ip interface brief
    show ip route
    show ip dhcp pool
    show ip dhcp binding

Expected: G0/0 and subinterfaces are up/up when the physical link and switch trunk are operational; connected routes exist for all five routed networks; DHCP bindings appear after clients request addresses.

On each PC, select DHCP in Desktop > IP Configuration, then run ipconfig and ping its default gateway. The intended dynamic range is .21 through .254 because .1 through .20 are excluded.

## C. Server, DNS and HTTP
From an ADMIN or IT PC:

    ping 192.168.40.10
    ping www.smallbiz.local

Then browse to http://www.smallbiz.local. Expected: the server responds, DNS resolves the name to 192.168.40.10, and the HTTP page loads.

## D. ACL behaviour
From a Sales PC:
- Ping the actual DHCP address of an Administration PC. Expected: blocked by the inbound Sales ACL.
- Ping 192.168.40.10. Expected: permitted by the final permit rule.
- Open the internal website. Expected: HTTP permitted.

On R1, run show access-lists. ACL hit counters should increase after the matching traffic tests. This ACL blocks Sales-to-Admin only; it does not provide two-way isolation.

## E. Switch security and SSH
On each switch, run:

    show port-security
    show ip ssh
    show running-config

If VLAN 99 switch management SVIs are configured, test SSH from MGMT-PC using the switch management IP. Never expose passwords in public screenshots.

## F. Evidence log
Record date, device, command or test, observed result, pass/fail, and screenshot filename. Recommended evidence: topology; VLAN and trunk status; router interfaces and routes; DHCP lease; successful server ping; DNS and HTTP; ACL deny/permit tests; SSH and port-security status.

## Troubleshooting order
1. Check cable type, interface selection, and link state.
2. Check VLAN existence and access-port assignment.
3. Check trunk mode, allowed VLANs, and matching native VLAN.
4. Check router physical interface and subinterfaces.
5. Check DHCP pool network, gateway, and exclusions.
6. Check server IP, gateway, DNS service, and HTTP service.
7. Check ACL direction and hit counters.
8. Re-test and save evidence.