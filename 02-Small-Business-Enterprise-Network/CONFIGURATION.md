# Configuration Reference

This document summarizes the lab configuration plan. Apply commands from privileged EXEC mode unless otherwise indicated.

## 1. Router-on-a-stick on R1

    configure terminal
    interface gigabitEthernet 0/0
     description TRUNK_TO_SW1
     no ip address
     no shutdown
    exit
    interface gigabitEthernet 0/0.10
     encapsulation dot1Q 10
     ip address 192.168.10.1 255.255.255.0
    exit
    interface gigabitEthernet 0/0.20
     encapsulation dot1Q 20
     ip address 192.168.20.1 255.255.255.0
    exit
    interface gigabitEthernet 0/0.30
     encapsulation dot1Q 30
     ip address 192.168.30.1 255.255.255.0
    exit
    interface gigabitEthernet 0/0.40
     encapsulation dot1Q 40
     ip address 192.168.40.1 255.255.255.0
    exit
    interface gigabitEthernet 0/0.99
     encapsulation dot1Q 99
     ip address 192.168.99.1 255.255.255.0
    exit
    interface gigabitEthernet 0/0.999
     encapsulation dot1Q 999 native
     no ip address
    end
    write memory

## 2. VLANs and trunks

Create VLANs 10, 20, 30, 40, 99 and 999 on both switches. SW1 uses G0/1 to R1 and G0/2 to SW2 as trunks. SW2 uses G0/1 to SW1 as a trunk.

Example trunk configuration:
    interface gigabitEthernet 0/1
     switchport mode trunk
     switchport trunk native vlan 999
     switchport trunk allowed vlan 10,20,30,40,99,999
    exit

Ensure both ends of the SW1-SW2 link use native VLAN 999 and the same allowed VLAN list.

## 3. DHCP on R1

    ip dhcp excluded-address 192.168.10.1 192.168.10.20
    ip dhcp excluded-address 192.168.20.1 192.168.20.20
    ip dhcp excluded-address 192.168.30.1 192.168.30.20
    ip dhcp excluded-address 192.168.40.1 192.168.40.20
    ip dhcp excluded-address 192.168.99.1 192.168.99.20

Example pool:
    ip dhcp pool ADMIN_POOL
     network 192.168.10.0 255.255.255.0
     default-router 192.168.10.1
     dns-server 192.168.40.10
     domain-name smallbiz.local
    exit

Create equivalent pools for VLANs 20, 30, 40 and 99 using the matching subnet and gateway. Packet Tracer IOS may not support every IOS show command; use show ip dhcp pool and show ip dhcp binding to inspect pools and leases.

## 4. Server settings

| Setting | Value |
|---|---|
| IPv4 address | 192.168.40.10 |
| Mask | 255.255.255.0 |
| Gateway | 192.168.40.1 |
| DNS | 192.168.40.10 |

In Services > DNS, enable DNS and create A record www.smallbiz.local pointing to 192.168.40.10. In Services > HTTP, enable HTTP and optionally customize the landing page.

## 5. Sales ACL

    ip access-list extended SALES_SECURITY
     permit udp 192.168.20.0 0.0.0.255 host 192.168.40.10 eq 53
     permit tcp 192.168.20.0 0.0.0.255 host 192.168.40.10 eq 80
     permit tcp 192.168.20.0 0.0.0.255 host 192.168.40.10 eq 443
     deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255
     permit ip 192.168.20.0 0.0.0.255 any
    exit
    interface gigabitEthernet 0/0.20
     ip access-group SALES_SECURITY in
    end
    write memory

The final permit allows all other IP traffic from Sales. This ACL is directional and does not prevent Admin from initiating traffic toward Sales.

## 6. Port security

Apply only to user-facing access ports, never trunks. Example:
    interface range fastEthernet 0/1-5
     switchport port-security
     switchport port-security maximum 2
     switchport port-security mac-address sticky
     switchport port-security violation restrict

Adjust the interface range to match the connected end devices on each switch.

## 7. SSH management

    ip domain-name smallbiz.local
    username admin privilege 15 secret <CHOOSE-A-UNIQUE-SECRET>
    crypto key generate rsa
    ip ssh version 2
    line vty 0 15
     login local
     transport input ssh

Do not publish real passwords or private keys. If enabling remote management, configure a unique VLAN 99 SVI on each switch and set ip default-gateway 192.168.99.1. Suggested addresses: SW1 192.168.99.2/24 and SW2 192.168.99.3/24. Confirm VLAN 99 is active and carried across trunks.

## 8. Save and verify

    end
    write memory
    show running-config
    show ip interface brief
    show ip route