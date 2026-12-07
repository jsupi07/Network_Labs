ASBR3#sh run
Building configuration...

hostname ASBR3
!
multilink bundle-name authenticated
mpls label protocol ldp
!
!
redundancy
!
!
interface Loopback3
 ip address 3.3.3.3 255.255.255.255
 ip router isis CORE
!
interface Ethernet0/0
 description #CONNECT TO P1#
 ip address 10.3.3.1 255.255.255.254
 ip router isis CORE
 mpls ip
 isis network point-to-point
!
interface Ethernet0/1
 description #CONNECT TO ASBR4#
 ip address 10.11.11.0 255.255.255.254
 mpls bgp forwarding
!
interface Ethernet0/2
 description #CONNECT TO RR1#
 ip address 10.2.2.1 255.255.255.254
 ip router isis CORE
 mpls ip
 isis network point-to-point
!
interface Ethernet0/3
 no ip address
 shutdown
!
router isis CORE
 net 49.0001.0000.0000.0003.00
 is-type level-2-only
 metric-style wide
!
router bgp 600
 bgp router-id 3.3.3.3
 bgp log-neighbor-changes
 no bgp default ipv4-unicast
 neighbor 7.7.7.7 remote-as 600
 neighbor 7.7.7.7 update-source Loopback3
 neighbor 10.11.11.1 remote-as 500
 !
 address-family ipv4
  neighbor 7.7.7.7 activate
  neighbor 7.7.7.7 next-hop-self
  neighbor 7.7.7.7 send-label
  neighbor 10.11.11.1 activate
  neighbor 10.11.11.1 send-label
 exit-address-family
!
ip forward-protocol nd
!
!
no ip http server
no ip http secure-server
!
!
mpls ldp router-id Loopback3 force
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