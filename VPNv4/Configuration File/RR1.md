RR1#sh run
Building configuration...

hostname RR1
!
multilink bundle-name authenticated
mpls label protocol ldp
!
!
redundancy
!
!
interface Loopback7
 ip address 7.7.7.7 255.255.255.255
 ip router isis CORE
!
interface Ethernet0/0
 no ip address
 shutdown
!
interface Ethernet0/1
 no ip address
 shutdown
!
interface Ethernet0/2
 description #CONNECT TO ASBR3#
 ip address 10.2.2.0 255.255.255.254
 ip router isis CORE
 mpls ip
 isis network point-to-point
!
interface Ethernet0/3
 description #CONNECT TO ASBR1#
 ip address 10.1.1.0 255.255.255.254
 ip router isis CORE
 mpls ip
 isis network point-to-point
!
router isis CORE
 net 49.0001.0000.0000.0007.00
 is-type level-2-only
 metric-style wide
!
router bgp 600
 bgp router-id 7.7.7.7
 bgp log-neighbor-changes
 no bgp default ipv4-unicast
 neighbor 1.1.1.1 remote-as 600
 neighbor 1.1.1.1 update-source Loopback7
 neighbor 3.3.3.3 remote-as 600
 neighbor 3.3.3.3 update-source Loopback7
 !
 address-family ipv4
  neighbor 1.1.1.1 activate
  neighbor 1.1.1.1 route-reflector-client
  neighbor 1.1.1.1 send-label
  neighbor 3.3.3.3 activate
  neighbor 3.3.3.3 route-reflector-client
  neighbor 3.3.3.3 send-label
 exit-address-family
!
ip forward-protocol nd
!
!
no ip http server
no ip http secure-server
!
!
mpls ldp router-id Loopback7 force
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