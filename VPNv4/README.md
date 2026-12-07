```diff

@@ Inter-AS MPLS L3VPN Lab (Option C): VPNv4 Across Three Service Providers @@

+Overview:
This laboratory project demonstrates an **Inter-AS MPLS Layer 3 VPN (Option C) architecture spanning three autonomous systems: ISP_B (AS 400), ISP_A (AS 600, transit) and ISP_C (AS 500). Two customers (CUST_A and CUST_B) with overlapping address space connect their remote sites across providers, using VRFs, MP-BGP VPNv4 and a label-switched path built end to end between the PEs and the Route Reflectors.

+Topology Details:
 a) Underlay: IS-IS Level-2 inside each AS, with LDP for transport labels.
 b) Inter-AS Underlay: BGP IPv4 with labels (BGP-LU, RFC 3107) to advertise PE and RR loopbacks across AS boundaries.
 c) VPN Control Plane: iBGP VPNv4 between each PE and its Route Reflector, plus a multihop eBGP VPNv4 session between RR2 (AS 400) and RR3 (AS 500) with "next-hop-unchanged".
 d) PE-CE Routing: OSPF per VRF (one process per customer site), redistributed into and out of BGP.
 e) Customers: CUST_A (RD/RT 200:1) and CUST_B (RD/RT 100:1), each with one site in ISP_B and one in ISP_C.

+Key Components:
 a) Providers: ISP_B (PE1, P2, RR2, ASBR2), ISP_A (ASBR1, P1, RR1, ASBR3), ISP_C (ASBR4, P3, RR3, PE2).
 b) Route Reflectors: RR2 and RR3 exchange customer VPNv4 routes directly; the transit AS carries no customer routes.
 c) Customer Edge: R12 and R14 (CUST_A), R13 and R15 (CUST_B), with a PC behind each.

+Benefits of Inter-AS Option C:
1. Scalability: ASBRs only carry PE/RR loopbacks with labels, not customer VPN routes, so state does not grow with the number of customers.
2. Clean Transit Core: the transit provider needs no VRFs and no VPNv4 sessions, only label switching.
3. End-to-End LSP: traffic carries a three-label stack (transport / BGP / VPN), and next-hop-unchanged keeps the originating PE as the next hop.
4. Customer Isolation: RDs make overlapping prefixes unique, and Route Targets control which VRFs import which routes.

+Verification and Operational Logs
Consolidated outputs for the key devices (PE1, PE2, RR2, RR3, ASBR2, ASBR3, RR1, R12, R14) validate:
- IGP and LDP: "show isis neighbors", "show mpls ldp neighbor".
- BGP-LU: "show bgp ipv4 unicast labels" showing remote PE/RR loopbacks with outgoing labels.
- VPNv4: "show bgp vpnv4 unicast all" with remote customer prefixes pointing to the remote PE loopback.
- Dataplane: end-to-end ping between sites and a traceroute showing the label stack across all three ASes.
- Customer routing: remote LANs learned by the CEs via OSPF.

```