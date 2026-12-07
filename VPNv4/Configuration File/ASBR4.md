ASBR4#sh run
Building configuration...

hostname ASBR4
!
multilink bundle-name authenticated
mpls label protocol ldp
!
!
redundancy
!
!
interface Loopback11
 ip address 11.11.11.11 255.255.255.255
!
interface Ethernet0/0
 description #CONNECT TO P3#
 ip address 10.7.7.0 255.255.255.254
 ip router isis CORE
 mpls ip
 isis network point-to-point
!
interface Ethernet0/1
 description #CONNECT ASBR3#
 ip address 10.11.11.1 255.255.255.254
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
 net 49.0001.0000.0000.0011.00
 is-type level-2-only
 metric-style wide
 passive-interface Loopback11
!
router bgp 500
 bgp router-id 11.11.11.11
 bgp log-neighbor-changes
 no bgp default ipv4-unicast
 neighbor 9.9.9.9 remote-as 500
 neighbor 9.9.9.9 update-source Loopback11
 neighbor 10.11.11.0 remote-as 600
 !
 address-family ipv4
  neighbor 9.9.9.9 activate
  neighbor 9.9.9.9 next-hop-self
  neighbor 9.9.9.9 send-label
  neighbor 10.11.11.0 activate
  neighbor 10.11.11.0 send-label
 exit-address-family
!
ip forward-protocol nd
!
!
no ip http server
no ip http secure-server
!
!
mpls ldp router-id Loopback11 force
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
