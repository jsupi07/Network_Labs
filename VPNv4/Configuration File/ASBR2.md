ASBR2>sh run
Building configuration...

hostname ASBR2
!
multilink bundle-name authenticated
mpls label protocol ldp
!
!
redundancy
!
!
interface Loopback5
 ip address 5.5.5.5 255.255.255.255
!
interface Ethernet0/0
 description #CONNECT TO P2#
 ip address 10.6.6.0 255.255.255.254
 ip router isis CORE
 mpls ip
 isis network point-to-point
!
interface Ethernet0/1
 description #CONNECT TO ASBR1#
 ip address 10.10.10.0 255.255.255.254
 mpls bgp forwarding
!
interface Ethernet0/2
 no ip address
 shutdown
!
interface Ethernet0/3
 no ip address
 shutdown
!
router isis CORE
 net 49.0001.0000.0000.0005.00
 is-type level-2-only
 metric-style wide
 passive-interface Loopback5
!
router bgp 400
 bgp router-id 5.5.5.5
 bgp log-neighbor-changes
 no bgp default ipv4-unicast
 neighbor 6.6.6.6 remote-as 400
 neighbor 6.6.6.6 update-source Loopback5
 neighbor 10.10.10.1 remote-as 600
 !
 address-family ipv4
  neighbor 6.6.6.6 activate
  neighbor 6.6.6.6 next-hop-self
  neighbor 6.6.6.6 send-label
  neighbor 10.10.10.1 activate
  neighbor 10.10.10.1 send-label
 exit-address-family
!
ip forward-protocol nd
!
!
no ip http server
no ip http secure-server
!
!
mpls ldp router-id Loopback5 force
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