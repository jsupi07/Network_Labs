PE1#sh run
Building configuration...

hostname PE1
!
boot-start-marker
boot-end-marker
!
aqm-register-fnf
!
vrf definition CUST_A
 rd 200:1
 !
 address-family ipv4
  route-target export 200:1
  route-target import 200:1
 exit-address-family
!
vrf definition CUST_B
 rd 100:1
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
interface Loopback10
 ip address 10.10.10.10 255.255.255.255
!
interface Ethernet0/0
 description #CONNECT TO RR2#
 ip address 10.5.5.1 255.255.255.254
 ip router isis CORE
 mpls label protocol ldp
 mpls ip
 isis network point-to-point
!
interface Ethernet0/1
 description "To R12 (CUST_A)"
 vrf forwarding CUST_A
 ip address 172.16.0.0 255.255.255.254
!
interface Ethernet0/2
 description "To R13 (CUST_B)"
 vrf forwarding CUST_B
 ip address 172.16.1.0 255.255.255.254
!
interface Ethernet0/3
 no ip address
 shutdown
!
router ospf 1 vrf CUST_A
 router-id 10.10.10.10
 redistribute bgp 400 subnets
 network 172.16.0.0 0.0.0.1 area 0
!
router ospf 3 vrf CUST_B
 redistribute bgp 400 subnets
 network 172.16.1.0 0.0.0.1 area 0
!
router isis CORE
 net 49.0001.0000.0000.0010.00
 is-type level-2-only
 metric-style wide
 passive-interface Loopback10
!
router bgp 400
 bgp router-id 10.10.10.10
 bgp log-neighbor-changes
 no bgp default ipv4-unicast
 neighbor 6.6.6.6 remote-as 400
 neighbor 6.6.6.6 update-source Loopback10
 !
 address-family ipv4
  network 10.10.10.10 mask 255.255.255.255
  neighbor 6.6.6.6 activate
  neighbor 6.6.6.6 send-label
 exit-address-family
 !
 address-family vpnv4
  neighbor 6.6.6.6 activate
  neighbor 6.6.6.6 send-community extended
 exit-address-family
 !
 address-family ipv4 vrf CUST_A
  redistribute ospf 1 match internal external 1 external 2
 exit-address-family
 !
 address-family ipv4 vrf CUST_B
  redistribute ospf 3 match internal external 1 external 2
 exit-address-family
!
ip forward-protocol nd
!
!
no ip http server
no ip http secure-server
!
!
mpls ldp router-id Loopback10 force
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