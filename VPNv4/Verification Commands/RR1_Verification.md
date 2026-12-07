 ```diff
                                                    =====================================================
                                                                RR1 (AS 600) - Verification Outputs
                                                    =====================================================

----- 1. IS-IS / LDP -----

+RR1#show isis neighbors
Tag CORE:
System Id      Type Interface   IP Address      State Holdtime Circuit Id
ASBR1          L2   Et0/3       10.1.1.1        UP    20       02
ASBR3          L2   Et0/2       10.2.2.1        UP    22       02

+RR1#show mpls ldp neighbor | include Peer|State
    Peer LDP Ident: 1.1.1.1:0; Local LDP Ident 7.7.7.7:0
        State: Oper; Msgs sent/rcvd: 136/137; Downstream
    Peer LDP Ident: 3.3.3.3:0; Local LDP Ident 7.7.7.7:0
        State: Oper; Msgs sent/rcvd: 134/135; Downstream


----- 2. BGP IPv4 + labels -----

+RR1#show bgp ipv4 unicast summary | begin Neighbor
Neighbor        V           AS MsgRcvd MsgSent   TblVer  InQ OutQ Up/Down  State/PfxRcd
1.1.1.1         4          600     123     123        5    0    0 01:49:10        2
3.3.3.3         4          600     123     124        5    0    0 01:48:47        2

+RR1#show bgp ipv4 unicast labels
   Network          Next Hop      In label/Out label
   6.6.6.6/32       1.1.1.1         nolabel/25
   9.9.9.9/32       3.3.3.3         nolabel/27
   10.10.10.10/32   1.1.1.1         nolabel/26
   13.13.13.13/32   3.3.3.3         nolabel/28


----- 3. No VPN routes in the transit AS -----

+RR1#show bgp vpnv4 unicast all summary
      (no output: the transit AS has no VPNv4 sessions or routes)