 ```diff
                                                    =====================================================
                                                                PE1 (AS 400) - Verification Outputs
                                                    =====================================================

----- 1. IS-IS adjacencies (underlay) -----

+PE1#show isis neighbors
Tag CORE:
System Id      Type Interface   IP Address      State Holdtime Circuit Id
RR2            L2   Et0/0       10.5.5.0        UP    28       01


----- 2. LDP neighbors (transport labels) -----

+PE1#show mpls ldp neighbor | include Peer|State
    Peer LDP Ident: 6.6.6.6:0; Local LDP Ident 10.10.10.10:0
        State: Oper; Msgs sent/rcvd: 49/48; Downstream


----- 3. BGP IPv4 + labels (BGP-LU, Option C) -----

+PE1#show bgp ipv4 unicast summary | begin Neighbor
Neighbor        V           AS MsgRcvd MsgSent   TblVer  InQ OutQ Up/Down  State/PfxRcd
6.6.6.6         4          400      67      68        5    0    0 00:54:38        3

+PE1#show bgp ipv4 unicast labels
   Network          Next Hop      In label/Out label
   6.6.6.6/32       6.6.6.6         nolabel/imp-null
   9.9.9.9/32       5.5.5.5         nolabel/24
   10.10.10.10/32   0.0.0.0         imp-null/nolabel
   13.13.13.13/32   5.5.5.5         nolabel/25


----- 4. VPNv4 session with the Route Reflector -----

+PE1#show bgp vpnv4 unicast all summary | begin Neighbor
Neighbor        V           AS MsgRcvd MsgSent   TblVer  InQ OutQ Up/Down  State/PfxRcd
6.6.6.6         4          400      68      70       13    0    0 00:55:44        4


----- 5. VRF summary -----

+PE1#sh ip vrf
  Name                             Default RD            Interfaces
  CUST_A                           200:1                 Et0/1
  CUST_B                           100:1                 Et0/2


----- 6. OSPF neighbors (PE-CE) -----

+PE1#sh ip ospf neighbor
Neighbor ID     Pri   State           Dead Time   Address         Interface
172.20.0.254      1   FULL/DR         00:00:32    172.16.1.1      Ethernet0/2
192.168.0.254     1   FULL/DR         00:00:36    172.16.0.1      Ethernet0/1


----- 7. VPNv4 table -----

+PE1#sh bgp vpnv4 unicast all
BGP table version is 13, local router ID is 10.10.10.10
Status codes: s suppressed, d damped, h history, * valid, > best, i - internal,
              r RIB-failure, S Stale, m multipath, b backup-path, f RT-Filter,
              x best-external, a additional-path, c RIB-compressed,
Origin codes: i - IGP, e - EGP, ? - incomplete
RPKI validation codes: V valid, I invalid, N Not found

     Network          Next Hop            Metric LocPrf Weight Path
Route Distinguisher: 100:1 (default for vrf CUST_B)
 *>  172.16.1.0/31    0.0.0.0                  0         32768 ?
 *>i 172.16.3.0/31    13.13.13.13              0    100      0 500 ?
 *>  172.20.0.0/24    172.16.1.1              20         32768 ?
 *>i 172.20.1.0/24    13.13.13.13              0    100      0 500 ?
Route Distinguisher: 200:1 (default for vrf CUST_A)
 *>  172.16.0.0/31    0.0.0.0                  0         32768 ?
 *>i 172.16.2.0/31    13.13.13.13              0    100      0 500 ?
 *>  192.168.0.0      172.16.0.1              20         32768 ?
 *>i 192.168.1.0      13.13.13.13              0    100      0 500 ?


----- 8. VRF routing tables -----

+PE1#show ip route vrf CUST_A | begin Gateway
Gateway of last resort is not set

      172.16.0.0/16 is variably subnetted, 3 subnets, 2 masks
C        172.16.0.0/31 is directly connected, Ethernet0/1
L        172.16.0.0/32 is directly connected, Ethernet0/1
B        172.16.2.0/31 [200/0] via 13.13.13.13, 00:57:00
O     192.168.0.0/24 [110/20] via 172.16.0.1, 00:59:11, Ethernet0/1
B     192.168.1.0/24 [200/0] via 13.13.13.13, 00:57:00

+PE1#show ip route vrf CUST_B | begin Gateway
Gateway of last resort is not set

      172.16.0.0/16 is variably subnetted, 3 subnets, 2 masks
C        172.16.1.0/31 is directly connected, Ethernet0/2
L        172.16.1.0/32 is directly connected, Ethernet0/2
B        172.16.3.0/31 [200/0] via 13.13.13.13, 00:59:36
      172.20.0.0/24 is subnetted, 2 subnets
O        172.20.0.0 [110/20] via 172.16.1.1, 01:01:46, Ethernet0/2
B        172.20.1.0 [200/0] via 13.13.13.13, 00:59:36



----- 9. Remote route detail (RT, next-hop, VPN label) -----

+PE1#show bgp vpnv4 unicast all 192.168.1.0/24
BGP routing table entry for 200:1:192.168.1.0/24, version 13
Paths: (1 available, best #1, table CUST_A)
  Not advertised to any peer
  Refresh Epoch 1
  500
    13.13.13.13 (metric 30) (via default) from 6.6.6.6 (6.6.6.6)
      Origin incomplete, metric 0, localpref 100, valid, internal, best
      Extended Community: RT:200:1 OSPF DOMAIN ID:0x0005:0x000000020200
        OSPF RT:0.0.0.0:2:0 OSPF ROUTER ID:13.13.13.13:0
      mpls labels in/out nolabel/25
      rx pathid: 0, tx pathid: 0x0


----- 10. End-to-end LSP to the remote PE -----

+PE1#ping 13.13.13.13 source 10.10.10.10
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 13.13.13.13, timeout is 2 seconds:
Packet sent with a source address of 10.10.10.10
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/5/6 ms

+PE1#traceroute 13.13.13.13 source 10.10.10.10
Type escape sequence to abort.
Tracing the route to 13.13.13.13
VRF info: (vrf in name/id, vrf out name/id)
  1 10.5.5.0 [MPLS: Labels 21/25 Exp 0] 2 msec 2 msec 1 msec
  2 10.4.4.1 [MPLS: Labels 21/25 Exp 0] 1 msec 2 msec 1 msec
  3 10.6.6.0 [MPLS: Label 25 Exp 0] 1 msec 1 msec 0 msec
  4 10.10.10.1 [MPLS: Label 28 Exp 0] 1 msec 1 msec 1 msec
  5 10.1.1.0 [MPLS: Labels 22/28 Exp 0] 1 msec 2 msec 1 msec
  6 10.2.2.1 [MPLS: Label 28 Exp 0] 0 msec 2 msec 0 msec
  7 10.11.11.1 [MPLS: Label 23 Exp 0] 1 msec 1 msec 1 msec
  8 10.7.7.1 [MPLS: Label 21 Exp 0] 1 msec 1 msec 1 msec
  9 10.8.8.0 [MPLS: Label 21 Exp 0] 0 msec 5 msec 6 msec
 10 10.9.9.1 5 msec 1 msec *