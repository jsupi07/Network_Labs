RR2#sh run
Building configuration...

hostname RR2
!
multilink bundle-name authenticated
mpls label protocol ldp
!
!
redundancy
!
!
interface Loopback6
 ip address 6.6.6.6 255.255.255.255
 ip router isis CORE
!
interface Ethernet0/0
 description #CONNECT TO PE1#
 ip address 10.5.5.0 255.255.255.254
 ip router isis CORE
 mpls ip
 isis network point-to-point
!
interface Ethernet0/1
 description #CONNECT TO P2#
 ip address 10.4.4.0 255.255.255.254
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
 net 49.0001.0000.0000.0006.00
 is-type level-2-only
 metric-style wide
!
router bgp 400
 bgp router-id 6.6.6.6
 bgp log-neighbor-changes
 no bgp default ipv4-unicast
 no bgp default route-target filter
 neighbor 5.5.5.5 remote-as 400
 neighbor 5.5.5.5 update-source Loopback6
 neighbor 9.9.9.9 remote-as 500
 neighbor 9.9.9.9 ebgp-multihop 255
 neighbor 9.9.9.9 update-source Loopback6
 neighbor 10.10.10.10 remote-as 400
 neighbor 10.10.10.10 update-source Loopback6
 !
 address-family ipv4
  network 6.6.6.6 mask 255.255.255.255
  neighbor 5.5.5.5 activate
  neighbor 5.5.5.5 route-reflector-client
  neighbor 5.5.5.5 send-label
  neighbor 10.10.10.10 activate
  neighbor 10.10.10.10 route-reflector-client
  neighbor 10.10.10.10 send-label
 exit-address-family
 !
 address-family vpnv4
  neighbor 9.9.9.9 activate
  neighbor 9.9.9.9 send-community extended
  neighbor 9.9.9.9 next-hop-unchanged
  neighbor 10.10.10.10 activate
  neighbor 10.10.10.10 send-community extended
  neighbor 10.10.10.10 route-reflector-client
 exit-address-family
!
ip forward-protocol nd
!
!
no ip http server
no ip http secure-server
!
!
mpls ldp router-id Loopback6 force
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