# 🔥 Hard Networking Repair Assessment

**Date:** 17 August 2026  
**Scope:** Networking Fundamentals — OSI Layers 1–4  
**Questions:** 30  
**Score:** 28/30  
**Result:** **93.3%**

---

## 🎯 Objective

This assessment was designed as a hard self-evaluation before progressing
to the next networking topics.

The questions deliberately mix concepts instead of testing them in isolation.

Main areas tested:

- Ethernet and switching
- MAC address learning
- ARP
- IPv4 addressing
- Subnetting
- Default gateway logic
- VLANs
- Access and trunk ports
- Broadcast domains
- DHCP
- NAT
- TCP
- UDP
- Layer 2 / Layer 3 / Layer 4 interaction
- Basic troubleshooting

---

# 📝 Assessment

## Question 1

Two switches are connected by a trunk carrying VLAN 10, VLAN 20 and VLAN 30.

PC-B belongs to VLAN 20 and sends an Ethernet frame with destination MAC:

`FF:FF:FF:FF:FF:FF`

On the second switch:

- PC-C → VLAN 20
- PC-D → VLAN 10
- PC-E → VLAN 30

What happens?

**A.** The broadcast reaches PC-C, PC-D and PC-E.  
**B.** The frame crosses the trunk as VLAN 20 traffic and can reach PC-C only.  
**C.** Broadcast frames cannot cross trunk links.  
**D.** The switch converts the traffic from VLAN 20 to VLAN 10.

**My answer:** B  
**Result:** ✅ Correct

---

## Question 2

A switch receives a frame on Fa0/4:

- Source MAC: `CC:CC:CC:CC:CC:CC`
- Destination MAC: `AA:AA:AA:AA:AA:AA`

The MAC table already contains:

- Fa0/1 → `AA:AA:AA:AA:AA:AA`
- Fa0/2 → `BB:BB:BB:BB:BB:BB`

What does the switch do?

**A.** Learns `CC...` on Fa0/4 and forwards the frame only out Fa0/1.  
**B.** Learns `AA...` on Fa0/4 and floods the frame.  
**C.** Learns `CC...` on Fa0/1 and forwards out Fa0/4.  
**D.** Sends an ARP Request before forwarding.

**My answer:** A  
**Result:** ✅ Correct

---

## Question 3

PC-A:

- IP: `192.168.10.20/24`
- Gateway: `192.168.10.1`
- VLAN 10

PC-B:

- IP: `192.168.20.30/24`
- VLAN 20

PC-A wants to communicate with PC-B.

What happens first?

**A.** PC-A ARPs for PC-B across both VLANs.  
**B.** PC-A determines the destination is remote and ARPs for its default gateway.  
**C.** PC-A sends a TCP SYN directly to PC-B's MAC.  
**D.** PC-A sends an ARP Request inside VLAN 20.

**My answer:** B  
**Result:** ✅ Correct

---

## Question 4

A new laptop joins a network without an IPv4 configuration.

Which statement correctly describes its initial DHCP Discover?

**A.** It first ARPs for the DHCP server.  
**B.** Source IP `0.0.0.0`, destination IP `255.255.255.255`, destination MAC `FF:FF:FF:FF:FF:FF`.  
**C.** It sends the Discover directly to the default gateway.  
**D.** It establishes a TCP connection first.

**My answer:** B  
**Result:** ✅ Correct

---

## Question 5

PC-A in VLAN 10 wants to communicate with PC-C in VLAN 10 on another switch.

The switches are connected by a trunk carrying VLAN 10 and VLAN 20.

PC-A does not know PC-C's MAC address.

What happens?

**A.** PC-A's ARP Request is flooded within VLAN 10 and can cross the trunk as VLAN 10 traffic.  
**B.** The ARP Request enters VLAN 10 and VLAN 20.  
**C.** The ARP Request is sent only across the trunk.  
**D.** The switch converts the broadcast into unicast.

**My answer:** A  
**Result:** ✅ Correct

---

## Question 6

A switch port is configured as an access port in VLAN 30.

Which statement is correct?

**A.** It normally carries traffic for VLAN 30 only and typically connects an end host.  
**B.** It carries VLAN 10, 20 and 30 simultaneously.  
**C.** It is used only between routers.  
**D.** It converts broadcast traffic into unicast.

**My answer:** A  
**Result:** ✅ Correct

---

## Question 7

A host in VLAN 20 sends a unicast frame to another VLAN 20 host located on another switch.

The switches are connected by a trunk carrying VLAN 20.

What happens?

**A.** Unicast cannot cross a trunk.  
**B.** The frame can cross the trunk as VLAN 20 traffic.  
**C.** The frame must first become a broadcast.  
**D.** The trunk changes it into VLAN 10 traffic.

**My answer:** B  
**Result:** ✅ Correct

---

## Question 8

PC-A and PC-B are in the same VLAN and subnet.

PC-A knows PC-B's IP address but not its MAC address.

What does PC-A do first?

**A.** Sends a TCP SYN.  
**B.** Sends an ARP Request as an Ethernet broadcast.  
**C.** Sends the frame to the default gateway.  
**D.** Sends DHCP Discover.

**My answer:** B  
**Result:** ✅ Correct

---

## Question 9

PC-A sends an ARP Request and PC-B replies.

Which statement is correct?

**A.** Request and Reply are both broadcast.  
**B.** ARP Request is broadcast; ARP Reply is normally unicast.  
**C.** Request is unicast; Reply is broadcast.  
**D.** Both are unicast.

**My answer:** B  
**Result:** ✅ Correct

---

## Question 10

A switch has:

- Fa0/1 → PC-A → VLAN 10
- Fa0/2 → PC-B → VLAN 10
- Fa0/3 → PC-C → VLAN 20
- Gi0/1 → trunk carrying VLAN 10 and VLAN 20

PC-A sends a broadcast.

Which interfaces are eligible to forward it?

**A.** Fa0/2, Fa0/3 and Gi0/1  
**B.** Fa0/2 and Gi0/1  
**C.** Gi0/1 only  
**D.** Fa0/2 only

**My answer:** B  
**Result:** ✅ Correct

---

## Question 11

A host in VLAN 30 sends a frame to a destination MAC that the switch does not know.

What happens?

**A.** The switch drops it.  
**B.** The switch floods it within VLAN 30 except through the incoming port.  
**C.** The switch floods it into every VLAN.  
**D.** The switch generates an ARP Request.

**My answer:** B  
**Result:** ✅ Correct

---

## Question 12

PC-A:

- IP: `192.168.50.70`
- Mask: `255.255.255.192`
- Gateway: `192.168.50.65`

Destination:

`192.168.50.120`

What does PC-A do?

**A.** ARPs for `192.168.50.120` and sends directly.  
**B.** ARPs for the gateway.  
**C.** Broadcasts the IP packet.  
**D.** Uses DHCP to discover the route.

**My answer:** A  
**Result:** ✅ Correct

---

## Question 13

PC-A:

- IP: `10.0.5.130`
- Mask: `255.255.255.224`
- Gateway: `10.0.5.129`

Destination:

`10.0.5.158`

What does PC-A do?

**A.** ARPs for `10.0.5.158` and sends directly.  
**B.** Sends to the default gateway.  
**C.** Broadcasts the packet.  
**D.** Uses ICMP to determine whether the destination is local.

**My answer:** A  
**Result:** ✅ Correct

---

## Question 14

A client successfully executes:

`ping 192.168.1.100`

But this fails:

`nc 192.168.1.100 443`

What is the most accurate conclusion?

**A.** Layer 3 reachability works, but TCP port 443 may be closed, filtered, or have no listening service.  
**B.** The destination is definitely offline.  
**C.** The subnet mask must be wrong.  
**D.** ARP is definitely failing.

**My answer:** A  
**Result:** ✅ Correct

---

## Question 15

A TCP client sends:

`SYN — Sequence Number = 1200`

The server replies:

`SYN-ACK — Sequence Number = 7000`

What should the server's acknowledgment number be?

**A.** 1200  
**B.** 1201  
**C.** 7000  
**D.** 7001

**My answer:** B  
**Result:** ✅ Correct

---

## Question 16

A TCP receiver advertises a smaller window size.

What is the main effect?

**A.** The sender reduces how much unacknowledged data it sends at once.  
**B.** The switch reduces its MAC table.  
**C.** The router decreases TTL more slowly.  
**D.** TCP changes to UDP.

**My answer:** A  
**Result:** ✅ Correct

---

## Question 17

A packet crosses Router R1.

When R1 forwards it onto the next Ethernet segment, what normally happens?

**A.** Original MAC addresses remain unchanged.  
**B.** R1 creates a new Layer 2 frame with MAC addresses appropriate for the next link, while source and destination IP addresses normally remain unchanged.  
**C.** Destination IP becomes the next-hop router's IP.  
**D.** R1 removes the TCP header.

**My answer:** B  
**Result:** ✅ Correct

---

## Question 18

An internal host opens this connection:

- Internal: `192.168.1.50:51000`
- Remote server: `203.0.113.20:443`

The router performs NAT.

A response arrives from the server.

What allows the router to determine that the traffic belongs to `192.168.1.50:51000`?

**A.** Switch MAC table  
**B.** Router NAT mapping/table  
**C.** ARP Request to the remote server  
**D.** The remote server changes the destination to the private IP

**My answer:** C  
**Result:** ❌ Incorrect

**Correct answer:** B

### What I learned

ARP and NAT solve different problems.

**ARP** resolves an IP address to a MAC address on the relevant local network.

The **NAT table** tracks translations/connections between internal and
external addressing so returning traffic can be mapped back to the
correct internal host and connection.

---

## Question 19

An internal PC initiates a connection to an Internet server.

Why can the returning response normally pass through NAT?

**A.** Every incoming Internet connection is automatically allowed.  
**B.** The router already has a NAT entry corresponding to the connection initiated internally.  
**C.** The Internet server knows the PC's private IP.  
**D.** ARP translates public addresses into private addresses.

**My answer:** B  
**Result:** ✅ Correct

---

## Question 20

A server inside a LAN must accept a new connection initiated from the Internet.

There is no existing NAT table entry created by an outbound connection.

What would normally be required?

**A.** ARP entry for the Internet client  
**B.** Port forwarding toward the internal server  
**C.** DHCP Discover  
**D.** Larger TCP window

**My answer:** B  
**Result:** ✅ Correct

---

## Question 21

PC-A is a new host in VLAN 10 and has no IP configuration.

It sends a DHCP Discover.

PC-B is in VLAN 10.  
PC-C is in VLAN 20.

Which statement is correct?

**A.** Both receive it because DHCP ignores VLAN boundaries.  
**B.** The DHCP Discover remains within VLAN 10 and does not automatically enter VLAN 20.  
**C.** DHCP Discover is unicast.  
**D.** The switch converts DHCP into ARP.

**My answer:** C  
**Result:** ❌ Incorrect

**Correct answer:** B

### What I learned

DHCP Discover is a **broadcast**, but Ethernet broadcasts remain inside
their Layer 2 broadcast domain.

A VLAN creates a separate broadcast domain.

Therefore:

**DHCP Discover = broadcast**

but:

**Broadcast does not automatically cross into another VLAN.**

---

## Question 22

A new PC in VLAN 30 sends DHCP Discover.

The DHCP server is connected to another switch but is also in VLAN 30.

The switches are connected by a trunk carrying VLAN 30.

What can happen?

**A.** DHCP Discover can cross the trunk as VLAN 30 broadcast traffic.  
**B.** Broadcast traffic cannot cross trunks.  
**C.** The trunk moves the Discover into every VLAN.  
**D.** The client must know the DHCP server's MAC first.

**My answer:** A  
**Result:** ✅ Correct

---

## Question 23

An application sends data using UDP.

A datagram is lost or corrupted.

Which statement is most accurate?

**A.** UDP automatically requests retransmission.  
**B.** UDP establishes TCP to recover it.  
**C.** UDP itself does not provide retransmission; recovery must be handled elsewhere if required.  
**D.** UDP uses sequence numbers to request the missing portion.

**My answer:** C  
**Result:** ✅ Correct

---

## Question 24

A switch MAC table is empty.

A frame arrives on Fa0/5:

- Source MAC: `AA:AA:AA:AA:AA:AA`
- Destination MAC: `BB:BB:BB:BB:BB:BB`

The destination is unknown.

What happens?

**A.** It learns BB on Fa0/5.  
**B.** It learns AA on Fa0/5 and floods the frame through the other appropriate ports.  
**C.** It learns both addresses on Fa0/5.  
**D.** It generates an ARP Request.

**My answer:** B  
**Result:** ✅ Correct

---

## Question 25

PC-A and PC-B are in the same VLAN and subnet.

PC-A's ARP cache is empty and the switch MAC table is also empty.

PC-A wants to ping PC-B.

What happens first?

**A.** PC-A broadcasts an ARP Request; the switch learns PC-A's source MAC and floods the broadcast within the VLAN.  
**B.** The switch generates ARP.  
**C.** ICMP Echo Request is sent before ARP.  
**D.** PC-A sends ARP directly to the gateway.

**My answer:** A  
**Result:** ✅ Correct

---

## Question 26

A new PC in VLAN 10 sends DHCP Discover.

The switch MAC table is empty.

What happens?

**A.** The switch learns the PC's source MAC and floods the broadcast within VLAN 10.  
**B.** The switch drops it because source IP is `0.0.0.0`.  
**C.** The switch converts it to unicast.  
**D.** The switch must know the DHCP server's MAC first.

**My answer:** A  
**Result:** ✅ Correct

---

## Question 27

A client opens a TCP connection:

- Client: `192.168.1.10:54000`
- Server: `192.168.1.50:443`

Which statement is correct?

**A.** 54000 identifies the server service.  
**B.** 443 identifies the server service while 54000 is the client-side source port.  
**C.** Both sides must use port 443.  
**D.** Port numbers belong to Layer 3.

**My answer:** B  
**Result:** ✅ Correct

---

## Question 28

PC-A wants to establish a TCP connection with a server on another subnet.

PC-A already knows the gateway's MAC address.

Which combination is correct for the first Ethernet frame?

**A.** Destination MAC = server MAC; destination IP = server IP  
**B.** Destination MAC = gateway MAC; destination IP = gateway IP  
**C.** Destination MAC = gateway MAC; destination IP = remote server IP; destination port = server service port  
**D.** Destination MAC = broadcast

**My answer:** C  
**Result:** ✅ Correct

---

## Question 29

A new PC in VLAN 20 sends DHCP Discover.

The DHCP server is on another switch but also belongs to VLAN 20.

The switches are connected by a trunk carrying VLAN 20.

What happens?

**A.** DHCP Discover can cross the trunk as VLAN 20 broadcast traffic.  
**B.** Broadcasts are restricted to one physical switch.  
**C.** The trunk sends the Discover into every VLAN.  
**D.** DHCP becomes unicast when it reaches the trunk.

**My answer:** A  
**Result:** ✅ Correct

---

## Question 30

A new host in VLAN 10 receives its IP configuration using DHCP.

It then wants to establish a TCP connection with a server on another subnet.

Which sequence is most accurate?

**A.** DHCP Discover → Offer → Request → ACK → ARP for default gateway → TCP SYN encapsulated in an IP packet addressed to the remote server → Ethernet frame addressed to the gateway MAC

**B.** DHCP Discover → ARP for remote server → TCP SYN directly to remote server MAC → DHCP ACK

**C.** DHCP Discover → TCP SYN → ARP for gateway → DHCP Offer

**D.** ARP for DHCP server → DHCP Discover → TCP SYN broadcast

**My answer:** A  
**Result:** ✅ Correct

---

# 📊 Final Result

**Correct:** 28/30  
**Incorrect:** 2/30  
**Score:** **93.3%**

---

# ❌ Errors Identified

## 1. NAT Table vs ARP

I incorrectly selected ARP when determining how returning Internet
traffic is mapped back to an internal connection.

### Correct mental model

**ARP → IP-to-MAC resolution on the local network**

**NAT table → tracks address/port translations and connection mappings**

---

## 2. DHCP Discover + VLAN Boundary

I incorrectly identified DHCP Discover as unicast in one VLAN scenario.

### Correct mental model

**DHCP Discover = broadcast**

However:

**One VLAN = one broadcast domain**

Therefore, a DHCP Discover broadcast remains inside its VLAN at Layer 2.

A trunk can carry that VLAN's broadcast traffic to another switch without
merging it with other VLANs.

---

# 📈 Areas Showing Strong Improvement

The assessment showed much stronger understanding of:

- VLAN broadcast domains
- Access vs trunk ports
- Broadcast traffic across trunk links
- ARP Request and ARP Reply
- Switch MAC learning
- Unknown unicast flooding
- IPv4 subnetting
- Same-subnet vs remote-subnet decisions
- Default gateway behavior
- TCP three-way handshake
- TCP sequence and acknowledgment numbers
- TCP flow control
- UDP behavior
- Layer 2 / Layer 3 / Layer 4 interaction
- Basic troubleshooting

---

# 🧠 Key Mental Models

### Switching

**Learn from SOURCE MAC → Forward using DESTINATION MAC**

### ARP

**Same subnet + unknown destination MAC → ARP**

### Remote Network

**Remote destination → send Layer 2 frame toward the default gateway**

### VLAN

**One VLAN = one broadcast domain**

### Access Port

**One VLAN**

### Trunk

**Multiple VLANs can traverse the link while remaining logically separated**

### DHCP

**Discover → Offer → Request → ACK**

### TCP

**Connection-oriented and reliable**

### UDP

**Connectionless with lower overhead and no built-in retransmission**

---

# 🚦 Decision

Despite achieving **93.3%**, I identified two remaining conceptual errors.

Instead of immediately moving to the next networking topics, I decided to
review those weaknesses and complete another targeted readiness assessment.

The objective is not simply to finish the material.

The objective is to understand it well enough to apply it.

---

> **Study → Test → Identify Weaknesses → Review → Retest → Progress**
