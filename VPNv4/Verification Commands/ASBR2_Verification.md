 ```diff
                                                    =====================================================
                                                                ASBR2 (AS 400) - Verification Outputs
                                                    =====================================================

----- 1. IS-IS / LDP -----

+ASBR2#show isis neighbors
Tag CORE:
System Id      Type Interface   IP Address      State Holdtime Circuit Id
P2             L2   Et0/0       10.6.6.1        UP    29       00

+ASBR2#show mpls ldp neighbor | include Peer|State
    Peer LDP Ident: 4.4.4.4:0; Local LDP Ident 5.5.5.5:0
        State: Oper; Msgs sent/rcvd: 112/109; Downstream


----- 2. BGP IPv4 sessions (iBGP + eBGP) -----

+ASBR2#show bgp ipv4 unicast summary | begin Neighbor
Neighbor        V           AS MsgRcvd MsgSent   TblVer  InQ OutQ Up/Down  State/PfxRcd
6.6.6.6         4          400     101      99        5    0    0 01:27:19        2
10.10.10.1      4          600      99     100        5    0    0 01:27:16        2
ASBR2#


----- 3. BGP-LU labels -----

+ASBR2#show bgp ipv4 unicast labels
   Network          Next Hop      In label/Out label
   6.6.6.6/32       6.6.6.6         19/imp-null
   9.9.9.9/32       10.10.10.1      24/27
   10.10.10.10/32   10.10.10.10     20/imp-null
   13.13.13.13/32   10.10.10.1      25/28


----- 4. Label swap at the border -----

+ASBR2#show mpls forwarding-table
Local      Outgoing   Prefix           Bytes Label   Outgoing   Next Hop
Label      Label      or Tunnel Id     Switched      interface
18         Pop Label  4.4.4.4/32       0             Et0/0      10.6.6.1
19         18         6.6.6.6/32       13782         Et0/0      10.6.6.1
20         19         10.10.10.10/32   10274         Et0/0      10.6.6.1
21         Pop Label  10.4.4.0/31      0             Et0/0      10.6.6.1
22         20         10.5.5.0/31      0             Et0/0      10.6.6.1
23         Pop Label  10.10.10.1/32    0             Et0/1      10.10.10.1
24         27         9.9.9.9/32       13496         Et0/1      10.10.10.1
25         28         13.13.13.13/32   8702          Et0/1      10.10.10.1