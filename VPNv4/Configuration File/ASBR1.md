ASBR1>sh run
Building configuration...

hostname ASBR1
!
multilink bundle-name authenticated
mpls label protocol ldp
!
!
redundancy
!
!
interface Loopback1
 ip address 1.1.1.1 255.255.255.255
 ip router isis CORE
!
interface Ethernet0/0
 description #CONNECT TO ASBR2#
 ip address 10.10.10.1 255.255.255.254
 mpls bgp forwarding
!
interface Ethernet0/1
 description #CONNECT TO P1#
 ip address 10.0.0.1 255.255.255.254
 ip router isis CORE
 mpls ip
 isis network point-to-point
!
interface Ethernet0/2
 no ip address
!
interface Ethernet0/3
 description #CONNECT TO RR1#
 ip address 10.1.1.1 255.255.255.254
 ip router isis CORE
 mpls ip
 isis network point-to-point
!
router isis CORE
 net 49.0001.0000.0000.0001.00
 is-type level-2-only
 metric-style wide
!
router bgp 600
 bgp router-id 1.1.1.1
 bgp log-neighbor-changes
 no bgp default ipv4-unicast
 neighbor 7.7.7.7 remote-as 600
 neighbor 7.7.7.7 update-source Loopback1
 neighbor 10.10.10.0 remote-as 400
 !
 address-family ipv4
  neighbor 7.7.7.7 activate
  neighbor 7.7.7.7 next-hop-self
  neighbor 7.7.7.7 send-label
  neighbor 10.10.10.0 activate
  neighbor 10.10.10.0 send-label
 exit-address-family
!
ip forward-protocol nd
!
!
no ip http server
no ip http secure-server
!
!
mpls ldp router-id Loopback1 force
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