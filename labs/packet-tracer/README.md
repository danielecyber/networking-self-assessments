# Packet Tracer Labs

This folder contains hands-on networking labs created while studying for the CompTIA Network+ N10-009 certification.

The labs are designed to reinforce Professor Messer lessons through practical configuration, verification, troubleshooting, and packet-flow analysis.

## Lab Method

Each lab follows this workflow:

**Build → Verify → Break → Diagnose → Explain**

## Completed Labs

### ShadowCore Lab 01 — Routing, ARP, and Default Gateway

File:
`ShadowCore_Lab_01_Routing_ARP_Default_Gateway.pkt`

Topics practiced:
- IPv4 addressing
- Default gateway
- Router interface configuration
- Inter-subnet communication
- ARP
- ICMP
- Layer 2 vs Layer 3 forwarding
- MAC addresses changing hop-by-hop
- IP addresses remaining end-to-end
- Basic troubleshooting with `show ip interface brief`
- Packet Tracer Simulation Mode

Key lesson:

A host sending traffic to a remote subnet forwards the Ethernet frame to its default gateway, while the destination IP remains the final remote host.
