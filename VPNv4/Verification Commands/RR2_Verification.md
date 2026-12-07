 ```diff 
                                                    =====================================================
                                                                RR2 (AS 400) - Verification Outputs
                                                    =====================================================

----- 1. IS-IS / LDP -----

+RR2#show isis neighbors
Tag CORE:
System Id      Type Interface   IP Address      State Holdtime Circuit Id
P2             L2   Et0/1       10.4.4.1        UP    26       01
PE1            L2   Et0/0       10.5.5.1        UP    28       00

+RR2#show mpls ldp neighbor | include Peer|State
    Peer LDP Ident: 10.10.10.10:0; Local LDP Ident 6.6.6.6:0
        State: Oper; Msgs sent/rcvd: 95/95; Downstream
    Peer LDP Ident: 4.4.4.4:0; Local LDP Ident 6.6.6.6:0
        State: Oper; Msgs sent/rcvd: 94/95; Downstream


----- 2. BGP IPv4 + labels -----

+RR2#show bgp ipv4 unicast summary | begin Neighbor
Neighbor        V           AS MsgRcvd MsgSent   TblVer  InQ OutQ Up/Down  State/PfxRcd
5.5.5.5         4          400      85      86        5    0    0 01:14:19        2
10.10.10.10     4          400      90      89        5    0    0 01:14:40        1

+RR2#show bgp ipv4 unicast labels
   Network          Next Hop      In label/Out label
   6.6.6.6/32       0.0.0.0         imp-null/nolabel
   9.9.9.9/32       5.5.5.5         nolabel/24
   10.10.10.10/32   10.10.10.10     nolabel/imp-null
   13.13.13.13/32   5.5.5.5         nolabel/25


----- 3. VPNv4 sessions (iBGP with PE + eBGP between RRs) -----

+RR2#show bgp vpnv4 unicast all summary | begin Neighbor
Neighbor        V           AS MsgRcvd MsgSent   TblVer  InQ OutQ Up/Down  State/PfxRcd
9.9.9.9         4          500      87      86        9    0    0 01:12:08        4
10.10.10.10     4          400      90      89        9    0    0 01:14:53        4


----- 4. VPNv4 table -----

+RR2#show bgp vpnv4 unicast all
BGP table version is 9, local router ID is 6.6.6.6
Status codes: s suppressed, d damped, h history, * valid, > best, i - internal,
              r RIB-failure, S Stale, m multipath, b backup-path, f RT-Filter,
              x best-external, a additional-path, c RIB-compressed,
Origin codes: i - IGP, e - EGP, ? - incomplete
RPKI validation codes: V valid, I invalid, N Not found

     Network          Next Hop            Metric LocPrf Weight Path
Route Distinguisher: 100:1
 *>i 172.16.1.0/31    10.10.10.10              0    100      0 ?
 *>  172.16.3.0/31    13.13.13.13                            0 500 ?
 *>i 172.20.0.0/24    10.10.10.10             20    100      0 ?
 *>  172.20.1.0/24    13.13.13.13                            0 500 ?
Route Distinguisher: 200:1
 *>i 172.16.0.0/31    10.10.10.10              0    100      0 ?
 *>  172.16.2.0/31    13.13.13.13                            0 500 ?
 *>i 192.168.0.0      10.10.10.10             20    100      0 ?
 *>  192.168.1.0      13.13.13.13                            0 500 ?


----- 5. Route detail (next-hop unchanged) -----

+RR2#show bgp vpnv4 unicast all 192.168.1.0/24
BGP routing table entry for 200:1:192.168.1.0/24, version 8
Paths: (1 available, best #1, no table)
  Advertised to update-groups:
     1
  Refresh Epoch 1
  500
    13.13.13.13 (metric 20) (via default) from 9.9.9.9 (9.9.9.9)
      Origin incomplete, localpref 100, valid, external, best
      Extended Community: RT:200:1 OSPF DOMAIN ID:0x0005:0x000000020200
        OSPF RT:0.0.0.0:2:0 OSPF ROUTER ID:13.13.13.13:0
      mpls labels in/out nolabel/25
      rx pathid: 0, tx pathid: 0x0