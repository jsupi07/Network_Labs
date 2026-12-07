 ```diff
                                                    =====================================================
                                                                ASBR3 (AS 600) - Verification Outputs
                                                    =====================================================

----- 1. BGP IPv4 sessions (iBGP + eBGP) -----

+ASBR3#show bgp ipv4 unicast summary | begin Neighbor
Neighbor        V           AS MsgRcvd MsgSent   TblVer  InQ OutQ Up/Down  State/PfxRcd
7.7.7.7         4          600     100      99        5    0    0 01:27:31        2
10.11.11.1      4          500      98     100        5    0    0 01:27:31        2


----- 2. BGP-LU labels -----

+ASBR3#show bgp ipv4 unicast labels
   Network          Next Hop      In label/Out label
   6.6.6.6/32       1.1.1.1         25/25
   9.9.9.9/32       10.11.11.1      27/20
   10.10.10.10/32   1.1.1.1         26/26
   13.13.13.13/32   10.11.11.1      28/23