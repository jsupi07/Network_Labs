 ```diff 
                                                    =====================================================
                                                                RR3 (AS 500) - Verification Outputs
                                                    =====================================================

----- 1. VPNv4 sessions (iBGP with PE + eBGP between RRs) -----

+RR3#show bgp vpnv4 unicast all summary | begin Neighbor
Neighbor        V           AS MsgRcvd MsgSent   TblVer  InQ OutQ Up/Down  State/PfxRcd
6.6.6.6         4          400     154     156        9    0    0 02:13:47        4
13.13.13.13     4          500     157     156        9    0    0 02:15:10        4


----- 2. Route detail (next-hop unchanged) -----

+RR3#show bgp vpnv4 unicast all 192.168.0.0/24
BGP routing table entry for 200:1:192.168.0.0/24, version 8
Paths: (1 available, best #1, no table)
  Advertised to update-groups:
     1
  Refresh Epoch 1
  400
    10.10.10.10 (metric 20) (via default) from 6.6.6.6 (6.6.6.6)
      Origin incomplete, localpref 100, valid, external, best
      Extended Community: RT:200:1 OSPF DOMAIN ID:0x0005:0x000000010200
        OSPF RT:0.0.0.0:2:0 OSPF ROUTER ID:10.10.10.10:0
      mpls labels in/out nolabel/25
      rx pathid: 0, tx pathid: 0x0
