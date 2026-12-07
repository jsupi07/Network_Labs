OSPF & GRE Tunneling Lab: Secure Site-to-Site Connectivity

Overview
This laboratory project demonstrates the implementation of a GRE (Generic Routing Encapsulation) Tunnel to establish end-to-end connectivity between geographically dispersed edge networks, using an intermediate router exclusively for transit. The lab showcases the integration of OSPF (Open Shortest Path First) over the tunnel interface to enable dynamic routing and topology discovery in a dual-stack (IPv4/IPv6) environment.

Topology Details:
Routing Protocol: OSPF (Process 1, Area 0).
Encapsulation: GRE Tunnel (Point-to-Point).
Network Stack: Dual Stack (IPv4 and IPv6).
Transport Role: Transit router acting as the underlay provider, with no visibility into the internal network prefixes.

Network Segments:
Edge R1: Loopback0 (192.168.1.1/24) and Loopback1 (172.16.1.1/24).
Edge R3: Loopback0 (30.30.30.30/32) and Loopback1 (172.16.3.1/24).
Underlay Link: Transit network 10.0.12.0/30 and 10.0.23.0/30.

Benefits of GRE Tunneling and OSPF Integration:
The implementation of GRE tunnels over an OSPF-routed underlay provides critical advantages for modern network design:

1. Protocol Independence: GRE allows for the encapsulation of virtually any protocol (including IPv6 inside IPv4) regardless of the underlay's capabilities, facilitating complex virtual topologies.

2. Logical Abstraction: The tunnel interface allows the two edge routers to appear as if they are directly connected (point-to-point adjacency), simplifying the management of OSPF neighbors across third-party transport networks.

3. Routing Scalability: By running OSPF over the tunnel, the network achieves dynamic convergence. If the underlay path changes, the GRE tunnel—and consequently the OSPF adjacency—can adapt, ensuring automated route recalculation without manual intervention.
