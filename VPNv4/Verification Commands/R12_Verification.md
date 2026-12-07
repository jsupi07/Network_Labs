 ```diff
                                                    =====================================================
                                                                R12 - Verification Outputs
                                                    =====================================================



----- 1. OSPF neighbor (towards the PE) -----

+R12#show ip ospf neighbor
Neighbor ID     Pri   State           Dead Time   Address         Interface
10.10.10.10       1   FULL/BDR        00:00:32    172.16.0.0      Ethernet0/0


----- 2. Routes learned from the remote site -----

+R12#show ip route ospf
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2
       i - IS-IS, su - IS-IS summary, L1 - IS-IS level-1, L2 - IS-IS level-2
       ia - IS-IS inter area, * - candidate default, U - per-user static route
       o - ODR, P - periodic downloaded static route, H - NHRP, l - LISP
       a - application route
       + - replicated route, % - next hop override

Gateway of last resort is not set

      172.16.0.0/16 is variably subnetted, 3 subnets, 2 masks
O E2     172.16.2.0/31 [110/1] via 172.16.0.0, 01:29:18, Ethernet0/0
O E2  192.168.1.0/24 [110/1] via 172.16.0.0, 01:29:18, Ethernet0/0


----- 3. End-to-end test -----

+R12#ping 192.168.1.254 source 192.168.0.254
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 192.168.1.254, timeout is 2 seconds:
Packet sent with a source address of 192.168.0.254
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/2/6 ms

+R12#traceroute 192.168.1.254 source 192.168.0.254
Type escape sequence to abort.
Tracing the route to 192.168.1.254
VRF info: (vrf in name/id, vrf out name/id)
  1 172.16.0.0 8 msec 6 msec 6 msec
  2 10.5.5.0 [MPLS: Labels 21/25/25 Exp 0] 13 msec 7 msec 7 msec
  3 10.4.4.1 [MPLS: Labels 21/25/25 Exp 0] 5 msec 8 msec 11 msec
  4 10.6.6.0 [MPLS: Labels 25/25 Exp 0] 12 msec 11 msec 10 msec
  5 10.10.10.1 [MPLS: Labels 28/25 Exp 0] 8 msec 12 msec 12 msec
  6 10.1.1.0 [MPLS: Labels 22/28/25 Exp 0] 12 msec 12 msec 13 msec
  7 10.2.2.1 [MPLS: Labels 28/25 Exp 0] 9 msec 5 msec 11 msec
  8 10.11.11.1 [MPLS: Labels 23/25 Exp 0] 4 msec 8 msec 7 msec
  9 10.7.7.1 [MPLS: Labels 21/25 Exp 0] 6 msec 12 msec 11 msec
 10 10.8.8.0 [MPLS: Labels 21/25 Exp 0] 13 msec 7 msec 11 msec
 11 172.16.2.0 [MPLS: Label 25 Exp 0] 12 msec 7 msec 7 msec
 12 172.16.2.1 13 msec 8 msec *
