```diff
                                                    =====================================================
                                                                PE2 (AS 500) - Verification Outputs
                                                    =====================================================

----- 1. VRF routing tables -----

+PE2#show ip route vrf CUST_A
Routing Table: CUST_A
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
B        172.16.0.0/31 [200/0] via 10.10.10.10, 01:56:33
C        172.16.2.0/31 is directly connected, Ethernet0/1
L        172.16.2.0/32 is directly connected, Ethernet0/1
B     192.168.0.0/24 [200/0] via 10.10.10.10, 01:56:33
O     192.168.1.0/24 [110/20] via 172.16.2.1, 01:57:16, Ethernet0/1

+PE2#show ip route vrf CUST_B
Routing Table: CUST_B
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
B        172.16.1.0/31 [200/0] via 10.10.10.10, 01:56:37
C        172.16.3.0/31 is directly connected, Ethernet0/2
L        172.16.3.0/32 is directly connected, Ethernet0/2
      172.20.0.0/24 is subnetted, 2 subnets
B        172.20.0.0 [200/0] via 10.10.10.10, 01:56:37
O        172.20.1.0 [110/20] via 172.16.3.1, 01:57:18, Ethernet0/2
PE2#


----- 2. End-to-end LSP to the remote PE -----

+PE2#ping 10.10.10.10 source 13.13.13.13
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 10.10.10.10, timeout is 2 seconds:
Packet sent with a source address of 13.13.13.13
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/5/6 ms

+PE2#traceroute 10.10.10.10 source 13.13.13.13
Type escape sequence to abort.
Tracing the route to 10.10.10.10
VRF info: (vrf in name/id, vrf out name/id)
  1 10.9.9.0 [MPLS: Labels 19/25 Exp 0] 1 msec 1 msec 1 msec
  2 10.8.8.1 [MPLS: Labels 18/25 Exp 0] 0 msec 5 msec 6 msec
  3 10.7.7.0 [MPLS: Label 25 Exp 0] 6 msec 2 msec 2 msec
  4 10.11.11.0 [MPLS: Label 26 Exp 0] 1 msec 1 msec 1 msec
  5 10.2.2.0 [MPLS: Labels 18/26 Exp 0] 0 msec 1 msec 1 msec
  6 10.1.1.1 [MPLS: Label 26 Exp 0] 1 msec 1 msec 1 msec
  7 10.10.10.0 [MPLS: Label 20 Exp 0] 1 msec 1 msec 1 msec
  8 10.6.6.1 [MPLS: Label 19 Exp 0] 1 msec 1 msec 1 msec
  9 10.4.4.0 [MPLS: Label 18 Exp 0] 0 msec 2 msec 0 msec
 10 10.5.5.1 1 msec 5 msec *
