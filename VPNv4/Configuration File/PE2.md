PE2#sh run
Building configuration...

hostname PE2
!
boot-start-marker
boot-end-marker
!
aqm-register-fnf
!
vrf definition CUST_A
 rd 200:1
 route-target export 200:1
 route-target import 200:1
 !
 address-family ipv4
  route-target export 200:1
  route-target import 200:1
 exit-address-family
!
vrf definition CUST_B
 rd 100:1
 route-target export 100:1
 route-target import 100:1
 !
 address-family ipv4
  route-target export 100:1
  route-target import 100:1
 exit-address-family
!
!
multilink bundle-name authenticated
mpls label protocol ldp
!
!
redundancy
!
!
interface Loopback13
 ip address 13.13.13.13 255.255.255.255
!
interface Ethernet0/0
 description #CONNECT TO RR3#
 ip address 10.9.9.1 255.255.255.254
 ip router isis CORE
 mpls label protocol ldp
 mpls ip
 isis network point-to-point
!
interface Ethernet0/1
 description "To R14 (CUST_A)"
 vrf forwarding CUST_A
 ip address 172.16.2.0 255.255.255.254
!
interface Ethernet0/2
 description "To R15 (CUST_B)"
 vrf forwarding CUST_B
 ip address 172.16.3.0 255.255.255.254
!
interface Ethernet0/3
 no ip address
 shutdown
!
router ospf 4 vrf CUST_B
 redistribute bgp 500 subnets
 network 172.16.3.0 0.0.0.1 area 0
!
router ospf 2 vrf CUST_A
 router-id 13.13.13.13
 redistribute bgp 500 subnets
 network 172.16.2.0 0.0.0.1 area 0
!
router isis CORE
 net 49.0001.0000.0000.0013.00
 is-type level-2-only
 metric-style wide
 passive-interface Loopback13
!
router bgp 500
 bgp router-id 13.13.13.13
 bgp log-neighbor-changes
 no bgp default ipv4-unicast
 neighbor 9.9.9.9 remote-as 500
 neighbor 9.9.9.9 update-source Loopback13
 !
 address-family ipv4
  network 13.13.13.13 mask 255.255.255.255
  neighbor 9.9.9.9 activate
  neighbor 9.9.9.9 send-label
 exit-address-family
 !
 address-family vpnv4
  neighbor 9.9.9.9 activate
  neighbor 9.9.9.9 send-community extended
 exit-address-family
 !
 address-family ipv4 vrf CUST_A
  redistribute ospf 2 match internal external 1 external 2
 exit-address-family
 !
 address-family ipv4 vrf CUST_B
  redistribute ospf 4 match internal external 1 external 2
 exit-address-family
!
ip forward-protocol nd
!
!
no ip http server
no ip http secure-server
!
!
mpls ldp router-id Loopback13
!
control-plane
!
!
line con 0
 logging synchronous
line aux 0
line vty 0 4
 login
 transport input none
!
!
end