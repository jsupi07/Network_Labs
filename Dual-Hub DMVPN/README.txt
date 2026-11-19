 Dual-Hub DMVPN Lab: Scalable Enterprise VPN Architecture

Overview:
This laboratory project demonstrates the implementation of a **Dual-Hub DMVPN (Dynamic Multipoint VPN)** architecture across multiple branch sites (Filiais) and a central headquarters (Matriz). The design utilizes mGRE (Multipoint GRE) tunnels, NHRP (Next Hop Resolution Protocol) for dynamic peer registration, and an Interior Gateway Protocol to manage routing and redundancy across both primary and secondary data centers.

Topology Details
 VPN Architecture: Dual-Hub DMVPN (mGRE tunnels with NHRP).
 Routing Protocol: EIGRP running over the dynamic tunnel overlay.
 Security: IPsec encryption protecting the transport underlay.
 Simulated Internal Networks: Loopback interfaces (192.168.2.252 and 192.168.3.252) representing internal LAN segments at the core sites.

Key Components:
 Matriz (Hubs): "HT_Hub1" and "HT_Hub2" providing redundant central termination points.
 Filiais (Spokes): "HT_Spoke1", "HT_Spoke2", and "HT_Spoke3" establishing dynamic spoke-to-spoke and hub-to-spoke tunnels.
 Underlay Providers: Simulated ISP clouds ("ISP_ZAP" and "ISP_PARATUS").

Benefits of Dual-Hub DMVPN Architecture
Implementing a dual-hub DMVPN design provides enterprise-grade resilience and scalability:

1. High Availability & Redundancy: If the primary hub or its ISP path fails, branch routers dynamically switch routing paths or maintain secondary adjacencies through the second hub, ensuring zero single points of failure.

2. Zero-Touch Spoke Provisioning: New branch offices can be added to the network topology without requiring static peer configurations on the central hubs, thanks to NHRP dynamic registration.

3. Optimized Bandwidth (Spoke-to-Spoke): DMVPN allows data packets between remote branches to take direct paths (Phase 3 optimization) rather than hairpinning through the central hub, reducing latency and core bandwidth consumption.

Verification and Operational Logs
To ensure proper tunnel registration and routing convergence, consolidated operational logs for the devices are available. These logs validate:
 NHRP Registrations: Verification of active peer mappings using `show dmvpn`.
 Neighbor Adjacencies: Confirmation of routing protocol neighbor states over the mGRE interface.
 Routing Table: Verification that prefixes (including the target loopbacks 192.168.2.252 and 192.168.3.252) are dynamically learned.