RR3#sh run
Building configuration...

hostname RR3
!
multilink bundle-name authenticated
mpls label protocol ldp
!
!
redundancy
!
!
interface Loopback9
 ip address 9.9.9.9 255.255.255.255
!
interface Loopback11
 no ip address
!
interface Ethernet0/0
 description #CONNECT TO PE2#
 ip address 10.9.9.0 255.255.255.254
 ip router isis CORE
 mpls ip
 isis network point-to-point
!
interface Ethernet0/1
 description #CONNECT TO P3#
 ip address 10.8.8.0 255.255.255.254
 ip router isis CORE
 mpls ip
 isis network point-to-point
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
 net 49.0001.0000.0000.0009.00
 is-type level-2-only
 metric-style wide
 passive-interface Loopback9
!
router bgp 500
 bgp router-id 9.9.9.9
 bgp log-neighbor-changes
 no bgp default ipv4-unicast
 no bgp default route-target filter
 neighbor 6.6.6.6 remote-as 400
 neighbor 6.6.6.6 ebgp-multihop 255
 neighbor 6.6.6.6 update-source Loopback9
 neighbor 11.11.11.11 remote-as 500
 neighbor 11.11.11.11 update-source Loopback9
 neighbor 13.13.13.13 remote-as 500
 neighbor 13.13.13.13 update-source Loopback9
 !
 address-family ipv4
  network 9.9.9.9 mask 255.255.255.255
  neighbor 11.11.11.11 activate
  neighbor 11.11.11.11 route-reflector-client
  neighbor 11.11.11.11 send-label
  neighbor 13.13.13.13 activate
  neighbor 13.13.13.13 route-reflector-client
  neighbor 13.13.13.13 send-label
 exit-address-family
 !
 address-family vpnv4
  neighbor 6.6.6.6 activate
  neighbor 6.6.6.6 send-community extended
  neighbor 6.6.6.6 next-hop-unchanged
  neighbor 13.13.13.13 activate
  neighbor 13.13.13.13 send-community extended
  neighbor 13.13.13.13 route-reflector-client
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