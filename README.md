# Network Security & GRC Labs

**Five hands-on labs where I learned how networks work from the cables up, then wrote the security rules a small organization would need to protect each layer.**

Each lab has two halves:
1. **The technical work:** building and testing networks, capturing real traffic, and investigating problems.
2. **The GRC work** (Governance, Risk & Compliance): writing a security policy based on what I found, plus a plain-language explanation for a non-technical business owner.

I completed these through the *Hacking the Workforce* network security / GRC pre-apprenticeship curriculum. I built my own lab environment (VirtualBox + Ubuntu Server, Cisco Packet Tracer) and designed my own practical exercises covering the same learning objectives.

---

## Highlights

- 🔍 **Investigated a duplicate IP address conflict**, where two devices claimed the same address, using ARP evidence and `arping`, then documented the root cause and the controls that would have prevented it *(Lab 2)*
- 🧱 **Designed a segmented network with VLSM and VLANs** in Cisco Packet Tracer, and proved the segments were isolated: devices in the same VLAN can talk, devices in different VLANs can't *(Lab 3)*
- 🕵️ **Hunted for "shadow IT"** (unapproved services) by comparing what a server *says* is running (`ss`) with what an outsider *sees* (`nmap`) *(Lab 4)*
- 📡 **Captured live traffic** with `tcpdump`: the TCP handshake, ARP requests, and NAT *(Labs 4–5)*
- 📝 **Wrote 5 security policies** and a **capstone network audit report** with top-3 recommendations *(Labs 1–5)*

**Same-VLAN traffic allowed, cross-VLAN traffic blocked (Lab 3):**

![Same-VLAN ping succeeds](lab3-vlsm-vlans-access-control/images/media/image1.png)

![Cross-VLAN ping fails](lab3-vlsm-vlans-access-control/images/media/image2.png)

---

## The labs

Each lab works up one step of the **OSI model**, the 7-layer framework that describes how data travels from a cable to an app.

| Lab | What it covers, in plain English | Technical skills | Policy written |
|---|---|---|---|
| [**1 — Physical & Data Link**](lab1-physical-datalink/) | Cables, hardware addresses, and how a switch learns where devices are | Cat 6/6a and fiber standards, MAC address structure, switch MAC tables, `ethtool` error counters | Physical-layer security |
| [**2 — IP Addressing**](lab2-ip-addressing/) | How computers get addresses, and what happens when two share one | Binary/hex, unicast/multicast/broadcast, subnet math, duplicate-IP investigation with `arping` | Network isolation (client health records) |
| [**3 — Subnetting & Access Control**](lab3-vlsm-vlans-access-control/) | Splitting one network into separate, right-sized sections | VLSM, VLAN design in Packet Tracer, access control matrix | Subnet allocation |
| [**4 — Handshake & Availability**](lab4-handshake-availability/) | How connections start, finding unapproved services, how private addresses reach the internet | `tcpdump` TCP handshake capture, `ss` + `nmap` port audit, NAT tracing | Service hardening standard |
| [**5 — Discovery, Routing & Compliance** (capstone)](lab5-discovery-routing-compliance/) | How traffic finds its way, how devices discover each other, and a final audit | Routing tables, ARP and ARP-spoofing risk, CDP/LLDP exposure, network audit report | Incident response & visibility |

📚 [**Networking Quick Reference**](reference/): a study sheet I built covering binary/hex conversion and subnetting fundamentals.

---

## Environment

- **VM:** Ubuntu Server 24.04 LTS running in VirtualBox
- **Network simulation:** Cisco Packet Tracer (VLANs, switch CLI, inter-VLAN routing tests)
- **Tools used across labs:** `ip`, `ss`, `nmap`, `tcpdump`, `arping`, `curl`, `ethtool`

## Skills demonstrated

Networking fundamentals (OSI model, TCP/IP) · subnetting & VLSM · VLANs and segmentation · packet capture (`tcpdump`) · port and service auditing (`ss`, `nmap`) · ARP and NAT analysis · incident investigation · security policy writing · audit reporting · explaining technical risk to non-technical leaders

<details>
<summary><b>📖 Key terms, explained simply</b> (click to expand)</summary>

| Term | Plain-English meaning |
|---|---|
| **GRC** | Governance, Risk & Compliance: the policies, risk decisions, and rules that keep an organization's technology secure and legal. |
| **OSI model** | A 7-layer way of describing networking, from physical cables (layer 1) up to applications (layer 7). |
| **MAC address** | A network card's built-in hardware ID. |
| **IP address** | A device's network address, which can change and is assigned by the network. |
| **Subnet / subnetting** | Dividing one network into smaller sections. |
| **VLSM** | Variable Length Subnet Masking: making each section exactly as big as it needs to be, so no addresses are wasted. |
| **VLAN** | A virtual network that keeps groups of devices separate even when they're plugged into the same switch. |
| **ARP** | How a device finds the hardware (MAC) address behind an IP address. Attackers can fake ARP replies ("ARP spoofing"). |
| **NAT** | Lets many devices with private addresses share one public internet address. |
| **TCP handshake** | The three-step "hello" (SYN, SYN-ACK, ACK) two computers exchange before talking. |
| **Shadow IT** | Software or services running without IT's approval or knowledge. |
| **CDP / LLDP** | Protocols network devices use to announce themselves to neighbors. Useful for admins, but they also leak information to attackers. |
| **Packet Tracer** | Cisco's free network simulator for building and testing networks virtually. |

</details>
