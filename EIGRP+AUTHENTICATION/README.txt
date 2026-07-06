EIGRP Lab: Router-on-a-Stick with HMAC-SHA-256 Authentication

Overview
This laboratory project demonstrates the implementation of EIGRP (Enhanced Interior Gateway Routing Protocol) in a multi-router topology. The core of this lab focuses on achieving inter-VLAN routing using a Router-on-a-Stick architecture while ensuring the integrity and security of the routing protocol control plane.

Topology Details
a) Routing Protocol: EIGRP (Autonomous System 20).

b) Routing Architecture: Router-on-a-Stick for VLAN segments.

c) Security: HMAC-SHA-256 authentication enabled on all EIGRP interfaces.


Network Segments:

R1 (VLAN 10/20): 172.16.1.0/24, 192.168.1.0/24

R3 (VLAN 30/40): 172.16.3.0/24, 192.168.3.0/24

Core Link: 10.0.12.0/30 and 10.0.23.0/30


Benefits of EIGRP Authentication:
Implementing authentication (in this case, HMAC-SHA-256) is an essential security practice in enterprise networks. The primary benefits include:

1. Protection against Man-in-the-Middle (MitM) attacks: It prevents attackers from intercepting and modifying routing updates exchanged between routers.

2. Prevention of Unauthorized Routers: It ensures that only devices configured with the correct secret key can form adjacencies, preventing the insertion of rogue equipment into the topology.

3. Mitigation of False Route Injection: It protects the routing table against route poisoning or traffic blackholing, ensuring that accepted routes originate only from validated neighbors.