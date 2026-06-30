# PARTE-3-DMVPN-Fase-2-IKEv1-
Script 1: HUB (R2)
! ####################################################
! CONFIGURACIÓN CENTRAL DMVPN FASE 2 - HUB (R2)
! Estudiante: Alison D. Caines B. - Matrícula 2024-1113
! ####################################################
configure terminal
interface Loopback10
 ip address 10.24.11.13 255.255.255.0
 description LAN_INTERNA_HUB
exit
crypto isakmp policy 10
 encr aes
 hash sha
 authentication pre-share
 group 2
exit
crypto isakmp key cisco123 address 0.0.0.0 0.0.0.0
crypto ipsec transform-set TS_DMVPN esp-aes esp-sha-hmac 
 mode transport
exit
crypto ipsec profile DMVPN_PROFILE
 set transform-set TS_DMVPN
exit
interface Tunnel0
 ip address 10.0.0.1 255.255.255.0
 no ip redirects
 ip mtu 1400
 ip nhrp authentication alison1113
 ip nhrp map multicast dynamic
 ip nhrp network-id 100
 ip tcp adjust-mss 1360
 ip ospf network point-to-multipoint
 ip ospf mtu-ignore
 tunnel source FastEthernet0/0
 tunnel mode gre multipoint
 tunnel protection ipsec profile DMVPN_PROFILE
exit
router ospf 1
 log-adjacency-changes
 network 10.0.0.0 0.0.0.255 area 0
 network 10.24.11.0 0.0.0.255 area 0
exit
end
write memory
Script 2: SPOKE 1 (R4)
Cisco CLI
! ####################################################
! CONFIGURACIÓN CLIENTE DMVPN FASE 2 - SPOKE 1 (R4)
! Estudiante: Alison D. Caines B. - Matrícula 2024-1113
! ####################################################
configure terminal
interface Loopback10
 ip address 10.4.11.13 255.255.255.0
 description LAN_SUCURSAL_1
exit
crypto isakmp policy 10
 encr aes
 hash sha
 authentication pre-share
 group 2
exit
crypto isakmp key cisco123 address 172.16.0.2
crypto ipsec transform-set TS_DMVPN esp-aes esp-sha-hmac 
 mode transport
exit
crypto ipsec profile DMVPN_PROFILE
 set transform-set TS_DMVPN
exit
interface Tunnel0
 ip address 10.0.0.4 255.255.255.0
 no ip redirects
 ip mtu 1400
 ip nhrp authentication alison1113
 ip nhrp map multicast 172.16.0.2
 ip nhrp map 10.0.0.1 172.16.0.2
 ip nhrp nhs 10.0.0.1
 ip nhrp network-id 100
 ip tcp adjust-mss 1360
 ip ospf network point-to-multipoint
 ip ospf mtu-ignore
 tunnel source GigabitEthernet2/0
 tunnel mode gre multipoint
 tunnel protection ipsec profile DMVPN_PROFILE
exit
router ospf 1
 log-adjacency-changes
 network 10.0.0.0 0.0.0.255 area 0
 network 10.4.11.0 0.0.0.255 area 0
exit
end
write memory
Script 3: SPOKE 2 (R3)
Cisco CLI
! ####################################################
! CONFIGURACIÓN CLIENTE DMVPN FASE 2 - SPOKE 2 (R3)
! Estudiante: Alison D. Caines B. - Matrícula 2024-1113
! ####################################################
configure terminal
interface Loopback10
 ip address 10.3.11.13 255.255.255.0
 description LAN_SUCURSAL_2
exit
crypto isakmp policy 10
 encr aes
 hash sha
 authentication pre-share
 group 2
exit
crypto isakmp key cisco123 address 172.16.0.2
crypto ipsec transform-set TS_DMVPN esp-aes esp-sha-hmac 
 mode transport
exit
crypto ipsec profile DMVPN_PROFILE
 set transform-set TS_DMVPN
exit
interface Tunnel0
 ip address 10.0.0.3 255.255.255.0
 no ip redirects
 ip mtu 1400
 ip nhrp authentication alison1113
 ip nhrp map multicast 172.16.0.2
 ip nhrp map 10.0.0.1 172.16.0.2
 ip nhrp nhs 10.0.0.1
 ip nhrp network-id 100
 ip tcp adjust-mss 1360
 ip ospf network point-to-multipoint
 ip ospf mtu-ignore
 tunnel source GigabitEthernet1/0
 tunnel mode gre multipoint
 tunnel protection ipsec profile DMVPN_PROFILE
exit
router ospf 1
 log-adjacency-changes
 network 10.0.0.0 0.0.0.255 area 0
 network 10.3.11.0 0.0.0.255 area 0
exit
end
write memory
