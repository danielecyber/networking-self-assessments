# networking-self-assessments
Networking self-assessments, troubleshooting scenarios, weak-point reviews, and progress tracking from fundamentals to advanced topics.
# 🌐 Networking Self-Assessments

This repository documents my networking learning process through
self-assessment tests, troubleshooting scenarios, targeted reviews,
and repeated testing.

My goal is not simply to complete lessons.

Before moving to new networking topics, I test whether I can actually
understand, explain, and apply the concepts I have studied.

---

## 🎯 Purpose

My study process follows a simple cycle:

**Study → Test → Identify Weaknesses → Review → Retest → Progress**

If an assessment exposes a weak area, I review that topic and test it
again before moving forward.

The objective is to build practical networking foundations rather than
rely only on passive learning or memorization.

---

## 📚 Current Scope

Current assessments cover networking concepts through OSI Layer 4,
including:

- Ethernet fundamentals
- MAC addresses
- Switch MAC address learning
- Unknown unicast flooding
- ARP
- IPv4 addressing
- Subnetting
- Default gateway logic
- Routing fundamentals
- VLANs
- Access and trunk ports
- Broadcast domains
- DHCP fundamentals
- NAT fundamentals
- TCP
- UDP
- TCP three-way handshake
- TCP sequence and acknowledgment numbers
- TCP flow control
- Layer 2 / Layer 3 / Layer 4 interaction
- Basic network troubleshooting

---

## 📊 Assessment Progress

| Assessment | Questions | Score | Result |
|---|---:|---:|---|
| Initial Assessment | 30 | 25/30 | 83.3% |
| Repair Assessment | 15 | 11/15 | 73.3% |
| Error Repair Assessment 2 | 15 | 14/15 | 93.3% |
| Hard Repair Assessment | 30 | 28/30 | 93.3% |
| Final Readiness Assessment | TBD | TBD | Pending |

---

## 🔎 Weakness-Driven Learning

The first assessments exposed weaknesses in areas such as:

- VLAN broadcast domains
- Access vs trunk ports
- Broadcast traffic across trunk links
- DHCP Discover behavior
- ARP behavior
- SSID and wireless terminology
- NAT table vs ARP

Instead of ignoring incorrect answers and continuing to the next
lesson, I created targeted assessments around those weaknesses.

This allowed me to repeatedly test the same concepts using different
network scenarios.

---

## 📈 Progress

### Initial Assessment

**Score: 25/30 — 83.3%**

The assessment revealed several concepts that required additional work,
particularly VLAN behavior, DHCP, ARP, and wireless terminology.

### Targeted Repair

I then focused specifically on the concepts that caused mistakes.

Rather than repeating identical questions, I used different scenarios
to test whether I understood the underlying networking behavior.

### Hard Repair Assessment

**Score: 28/30 — 93.3%**

The assessment included mixed scenarios involving:

- VLANs
- trunk and access ports
- ARP
- DHCP
- switching
- subnetting
- routing
- NAT
- TCP/UDP
- Layer 2/3/4 troubleshooting

Remaining areas identified for additional review:

- NAT table vs ARP
- DHCP broadcast behavior inside VLAN boundaries

---

## 🧠 Example Reasoning

When a host communicates with another host on the same subnet:

1. The sender determines that the destination is local.
2. If the destination MAC address is unknown, ARP is used.
3. An ARP Request is sent as a broadcast.
4. The destination replies with an ARP Reply.
5. The sender can then create the Ethernet frame for the destination.

When the destination is on another subnet:

1. The sender determines that the destination is remote.
2. The destination IP remains the remote host's IP address.
3. The Ethernet destination MAC is the default gateway's MAC address.
4. The router forwards the packet toward the remote network.
5. Layer 2 addressing changes as the packet moves between network links.

---

## 🧪 Learning Philosophy

Finishing a lesson does not necessarily mean understanding it.

For that reason, I use testing as part of the learning process rather
than only as a final evaluation.

A wrong answer is useful because it identifies exactly what needs
additional work.

My rule is:

> **Don't move forward just because the lesson is finished.  
> Move forward when the foundation is strong enough to support the next layer.**

---

## 🚧 Current Status

Networking fundamentals through **OSI Layer 4** are currently under
assessment.

Before progressing further, I will complete one final targeted
readiness test covering the remaining weak areas and mixed
troubleshooting scenarios.

---

## 🔜 Next Steps

- Final Layer 1–4 readiness assessment
- OSI Layers 5–7
- Additional Packet Tracer labs
- Wireshark traffic analysis
- Network troubleshooting scenarios
- Continued documentation of practical progress

---

## ⚠️ Disclaimer

These are personal self-assessment exercises created for educational
purposes.

They are not official CompTIA, Cisco, or certification exam questions
and should not be interpreted as exam dumps or official training
material.

---

## 👨‍💻 About Me

I am documenting my transition into IT and cybersecurity while building
strong foundations in Linux, networking, virtualization, system
administration, and security.

GitHub: [danielecyber](https://github.com/danielecyber)

> *"Discipline beats motivation. Build, break, learn, repeat."*
