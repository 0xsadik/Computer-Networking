# TCP/IP & OSI Models — Interactive Cybersecurity Study Note

## 0. How to Use This Note

| Element | What it means | How to use it |
|---|---|---|
| ▶ Collapsible block | Answer or deep-dive | Answer aloud first, then click |
| ❓ Mini-check / quiz | Self-test | Note your misses and reread that layer |
| `- [ ]` Checklist | Progress tracker | Tick in Obsidian, or edit `[ ]` to `[x]` |
| ASCII diagram | Flow or structure | Redraw it from memory |
| 💡 Beginner Note | Plain-language entry point | Read before the dense part |
| Exam Tip | CISSP / CCNA / OSCP fact | Add to your flashcards |
| 🔴 🛡️ 🧠 ⚠️ | Attack, defense, pro tip, warning | Scan for these when revising |

**Suggested paths**

- **Beginner:** sections 1 to 3, then 5, then Labs 1 to 3.
- **Professional:** sections 2 to 5, then 10.
- **Security learner:** the 🔴 and 🛡️ blocks, then sections 6, 7 and 9.

**Progress**

- [ ] I can name all 7 OSI layers in order
- [ ] I can map OSI to TCP/IP
- [ ] I can explain encapsulation
- [ ] I can give one attack and one defense per layer
- [ ] I scored at least 12/15 on the quiz

> ⚠️ **Legal warning:** Attack techniques are described so you can recognize and stop them. Test only systems you own or have written permission to test.

---

## 1. Why Models Matter (Beginner Bridge)

> **Beginner Note:** A network model is a way of splitting one big job ("get this message to that computer") into small jobs with clear owners.

Think of sending a letter.

| Postal step | Network equivalent |
|---|---|
| You write the letter | Application creates data |
| You choose a language or a secret code | Encoding and encryption |
| You number the pages and ask for a delivery receipt | Transport: sequencing and acknowledgment |
| You write the city and street address | Internet: IP addressing and routing |
| A local courier takes it to the next post office | Link: frame delivery to the next hop |
| Trucks and roads carry it | Physical: cables, light, radio |

### Why layered design exists

- **Separation of concerns:** a web developer does not need to know how Wi-Fi modulates radio waves.
- **Interoperability:** different vendors work together because each layer follows published standards.
- **Replaceability:** you can move from Ethernet to Wi-Fi without rewriting your browser.
- **Troubleshooting:** you can test one layer at a time and narrow down the fault.

### Why attackers think in layers

Each layer trusts something, and attackers abuse that trust. ARP trusts whoever answers. Classic DNS trusts a matching reply. A web app may trust user input. A control at one layer often cannot see an attack at another: a packet-filtering firewall can allow TCP 443 while SQL injection travels inside it, encrypted.

```
   Attacker's question at each layer
   +-------------------------------------------+
   | Application  : What input do you trust?   |
   | Transport    : What state can I exhaust?  |
   | Internet     : What source can I fake?    |
   | Link         : Who believes my answer?    |
   | Physical     : What can I touch or hear?  |
   +-------------------------------------------+
```

🛡️ The defender's answer is **defense in depth**: independent controls at several layers, so one failure does not become a breach.

---

## 2. The OSI Model (7 Layers)

The **Open Systems Interconnection** model is defined in ISO/IEC 7498-1 (also ITU-T X.200). It is a reference model: real protocols do not always fit neatly into one layer.

```
  SENDER (encapsulate, go down)          RECEIVER (de-encapsulate, go up)
  7 Application   [Data]        <---->   7 Application
  6 Presentation  [Data]        <---->   6 Presentation
  5 Session       [Data]        <---->   5 Session
  4 Transport     [Segment]     <---->   4 Transport
  3 Network       [Packet]      <---->   3 Network
  2 Data Link     [Frame]       <---->   2 Data Link
  1 Physical      [Bits]        =====>   1 Physical
                         (actual medium)
```

> **Exam Tip:** PDU means Protocol Data Unit. The classic order from L7 to L1 is Data, Data, Data, Segment (TCP) or Datagram (UDP), Packet, Frame, Bits.

### Layer 7 — Application

💡 **Analogy:** the content of your letter and the reason you are writing it.

- **PDU:** Data
- **Responsibilities:** network services for applications: web, mail, name resolution, file transfer, remote access, authentication exchanges.

| Protocol | Port / transport | Standard |
|---|---|---|
| HTTP / HTTPS | 80 / 443 TCP; HTTP/3 uses 443 UDP | RFC 9110, RFC 9114 |
| DNS | 53 UDP and TCP | RFC 1034, 1035 |
| DHCP | 67 server, 68 client, UDP | RFC 2131 |
| SMTP / submission | 25 / 587 TCP | RFC 5321, 6409 |
| SSH | 22 TCP | RFC 4251 to 4254 |
| FTP | 21 control, 20 active-mode data, TCP | RFC 959 |
| SNMP | 161, 162 UDP | RFC 3411 |

- **Devices and components:** web application firewall (WAF), forward and reverse proxies, API gateway, application-aware load balancer, mail gateway.
- **Encapsulation:** the application produces a message and hands it to the layers below. On receipt, it parses the bytes that lower layers delivered.

🔴 **ATTACK SURFACE**

- SQL injection, cross-site scripting, SSRF, broken access control (tools: Burp Suite, OWASP ZAP, sqlmap).
- Remote code execution in a library: **Log4Shell, CVE-2021-44228**.
- DNS cache poisoning: **Kaminsky flaw, CVE-2008-1447**.
- HTTP floods, including **HTTP/2 Rapid Reset, CVE-2023-44487**.
- Phishing, credential stuffing, DNS tunneling (tools: GoPhish, Hydra, iodine).

🛡️ **DEFENSIVE CONTROLS**

- Parameterized queries, output encoding, server-side authorization checks.
- WAF rules (for example, the OWASP Core Rule Set), rate limiting, phishing-resistant MFA.
- DNSSEC validation, source-port randomization, DNS query logging.
- SPF, DKIM and DMARC for mail; patching and dependency scanning.

🧠 **Pro Tip:** DNS logs are cheap and rich. Watch for very long labels, high-entropy subdomains, bursts of NXDOMAIN and unusual TXT queries.

❓ **Mini-check**

<details>
<summary>1. Does DNSSEC encrypt DNS queries?</summary>
<p>No. DNSSEC provides origin authentication and integrity for DNS data. For confidentiality between client and resolver, use DNS over TLS (port 853) or DNS over HTTPS (port 443).</p>
</details>

<details>
<summary>2. Why can a port-based firewall not stop SQL injection?</summary>
<p>It decides on addresses, ports and connection state. The malicious text is inside an allowed, often encrypted, web request. You need secure code, plus a WAF that sees the decrypted request.</p>
</details>

### Layer 6 — Presentation

💡 **Analogy:** a translator who also seals the letter in a coded envelope.

- **PDU:** Data
- **Responsibilities:** data representation, character encoding, serialization, compression, encryption and decryption.
- **Protocols and standards:** UTF-8 (RFC 3629), ASN.1 with BER/DER, JSON (RFC 8259), MIME (RFC 2045), JPEG, TLS record protection (commonly placed here).
- **Devices and components:** TLS libraries (OpenSSL), TLS termination proxies, serializers, codecs, hardware security modules.
- **Encapsulation:** transforms data before sending (serialize, compress, encrypt) and reverses it on receipt (decrypt, decompress, parse). TLS adds a record header and an authentication tag.

> **Exam Tip:** TLS does not map cleanly to OSI. Courses place it at L4, L5 or L6, or "between Transport and Application". For exam questions about encryption and format translation, choose Presentation.

🔴 **ATTACK SURFACE**

- **Heartbleed, CVE-2014-0160:** OpenSSL memory over-read through the TLS heartbeat extension. It was an implementation bug, not a flaw in TLS itself.
- **POODLE, CVE-2014-3566:** padding oracle against SSL 3.0.
- **CRIME, CVE-2012-4929:** compression leaks secrets.
- Downgrade attempts, TLS stripping, insecure deserialization, malformed-file parser bugs (tools: testssl.sh, sslyze, ysoserial).

🛡️ **DEFENSIVE CONTROLS**

- TLS 1.3, or TLS 1.2 with AEAD suites. Disable SSL 3.0, TLS 1.0 and 1.1 (RFC 8996).
- HSTS (RFC 6797), certificate validation, automated certificate renewal.
- Never deserialize untrusted objects into executable types. Validate against a schema.

🧠 **Pro Tip:** TLS 1.3 encrypts the server certificate, so passive sensors see less. ClientHello fingerprints (JA3, JA4) and server name (SNI) remain useful unless Encrypted Client Hello hides the real name.

❓ **Mini-check**

<details>
<summary>Is Base64 a form of encryption?</summary>
<p>No. Base64 is reversible encoding with no key. It protects nothing.</p>
</details>

### Layer 5 — Session

💡 **Analogy:** a meeting organizer who opens, tracks and closes a conversation.

- **PDU:** Data
- **Responsibilities:** establish, maintain, synchronize and end dialogs; checkpointing and resumption.
- **Protocols and standards:** RPC (RFC 5531; MS-RPC endpoint mapper on TCP 135), NetBIOS Session Service (TCP 139), SMB sessions (TCP 445), SOCKS5 (RFC 1928, TCP 1080), PPTP control (TCP 1723). Several of these span L5 to L7.
- **Devices and components:** session-aware gateways, SOCKS proxies, RPC runtimes, operating system session managers.
- **Encapsulation:** in modern stacks, usually no separate header. Session identifiers travel inside application messages.

🔴 **ATTACK SURFACE**

- Session hijacking and token replay: **Citrix Bleed, CVE-2023-4966**, leaked session tokens.
- SMB relay and null sessions (tools: Responder, Impacket, enum4linux).
- **SMBGhost, CVE-2020-0796:** remote code execution in SMBv3 compression.
- Exposed or vulnerable RPC services: **CVE-2022-26809**.

🛡️ **DEFENSIVE CONTROLS**

- Require SMB signing, disable SMBv1, block TCP 135, 139 and 445 at the internet edge.
- Short-lived, random session IDs; rotate after login; revoke on logout.
- Cookie flags `Secure`, `HttpOnly`, `SameSite`.

🧠 **Pro Tip:** Patching a token-leak bug does not kill stolen sessions. Revoke all active sessions after you patch.

❓ **Mini-check**

<details>
<summary>What does SMB signing prevent?</summary>
<p>It lets each side verify that messages come from the holder of the session key, which defeats tampering and SMB relay into that session. Signing is not the same as encryption.</p>
</details>

### Layer 4 — Transport

💡 **Analogy:** registered mail (TCP) versus a postcard (UDP).

- **PDU:** Segment (TCP), datagram (UDP)
- **Responsibilities:** process-to-process delivery using ports, multiplexing; TCP adds reliability, ordering, flow control and congestion control.
- **Protocols:** TCP (IP protocol 6, RFC 9293, which obsoletes RFC 793), UDP (17, RFC 768), SCTP (132, RFC 9260). QUIC (RFC 9000) is a secure transport running over UDP.
- **Devices and components:** stateful firewalls, L4 load balancers, OS socket stack, NAPT (which rewrites ports and addresses).
- **Encapsulation:** prepends a TCP header (20 to 60 bytes) or a UDP header (8 bytes). The receiver uses the destination port and connection tuple to pick a socket.

#### TCP handshake and flags

```
  Client                               Server
    | ---- SYN  seq=x ---------------->  |  (server: SYN-RECEIVED)
    | <--- SYN,ACK seq=y ack=x+1 ------  |
    | ---- ACK  ack=y+1 -------------->  |  (ESTABLISHED)
    | ....... data .....................  |
    | ---- FIN ----------------------->  |
    | <--- ACK ------------------------  |
    | <--- FIN ------------------------  |
    | ---- ACK ----------------------->  |  (client: TIME-WAIT)
```

| Flag | Meaning |
|---|---|
| SYN | Synchronize sequence numbers (open) |
| ACK | Acknowledgment field is valid |
| FIN | Sender has finished sending |
| RST | Abort the connection |
| PSH | Deliver to the application promptly |
| URG | Urgent pointer is valid |
| ECE / CWR | Explicit congestion notification |

🔴 **ATTACK SURFACE**

- **SYN flood:** many half-open connections fill the backlog (tool in labs you own: hping3). See RFC 4987.
- Port scanning (Nmap, masscan).
- TCP reset injection and session hijacking; off-path inference in Linux, **CVE-2016-5696**.
- **SACK Panic, CVE-2019-11477:** kernel crash from crafted SACK sequences.
- UDP reflection and amplification using spoofed sources (DNS, NTP, memcached).

🛡️ **DEFENSIVE CONTROLS**

- SYN cookies, backlog tuning, upstream DDoS scrubbing.
- Default-deny stateful firewall; close unused services.
- Disable or restrict amplifying UDP services; patch kernels.
- Example Suricata/Snort rule (tune the threshold to your traffic):

```
alert tcp any any -> $HOME_NET any (msg:"Possible SYN flood"; flags:S,12; detection_filter:track by_dst, count 500, seconds 5; sid:1000001; rev:1;)
```

🧠 **Pro Tip:** In scan results, `open` means SYN/ACK came back, `closed` means RST came back, and `filtered` usually means silence or an ICMP unreachable.

❓ **Mini-check**

<details>
<summary>1. A client sends SYN and receives RST,ACK. What does that mean?</summary>
<p>The host is reachable, but nothing accepts connections on that port (or a device is actively rejecting them).</p>
</details>

<details>
<summary>2. Why is UDP favored for reflection attacks?</summary>
<p>It has no handshake, so a spoofed source address is not verified by the transport itself. Replies go to the victim.</p>
</details>

### Layer 3 — Network

💡 **Analogy:** the postal address and the sorting centers that pick the route.

- **PDU:** Packet (IP datagram)
- **Responsibilities:** logical addressing, routing, forwarding, fragmentation.

| Protocol | IP protocol number | Standard |
|---|---|---|
| ICMP | 1 | RFC 792 |
| IGMP | 2 | RFC 9776 |
| IPv6 encapsulated in IPv4 | 41 | RFC 4213 |
| GRE | 47 | RFC 2784 |
| IPsec ESP / AH | 50 / 51 | RFC 4303, 4302 |
| ICMPv6 | 58 | RFC 4443 |
| OSPF | 89 | RFC 2328 |

IPv4 is RFC 791 and IPv6 is RFC 8200. BGP (RFC 4271) controls L3 routing but itself runs over TCP 179.

- **Devices and components:** routers, L3 switches, packet-filtering firewalls, VPN gateways.
- **Encapsulation:** adds an IP header (IPv4: 20 to 60 bytes; IPv6: 40 bytes plus optional extension headers). Each router decrements TTL or Hop Limit. In IPv4 it also recalculates the header checksum. IPv6 routers do not fragment.

> **Exam Tip:** Private IPv4 ranges (RFC 1918) are 10.0.0.0/8, 172.16.0.0/12 and 192.168.0.0/16. NAT is not a security control by itself.

🔴 **ATTACK SURFACE**

- IP spoofing; ICMP floods and Smurf amplification (tools in owned labs: Scapy, hping3).
- BGP prefix hijacks and route leaks.
- ICMP tunneling (ptunnel-ng); overlapping-fragment evasion.
- IPv6 parser flaws: **Bad Neighbor, CVE-2020-16898** and **CVE-2024-38063** (Windows TCP/IP remote code execution).

🛡️ **DEFENSIVE CONTROLS**

- Ingress and egress filtering (BCP 38: RFC 2827), uRPF.
- ACLs and segmentation between user, server and management networks.
- IPsec (RFC 4301) for protected tunnels.
- RPKI route origin validation (RFC 6811), BGP prefix filters.

⚠️ Do not block all ICMP. Path MTU Discovery needs it (RFC 1191, RFC 8201), and IPv6 depends on ICMPv6.

🧠 **Pro Tip:** IPv6 is often enabled on hosts even when nobody monitors it. Check that your IPv4 rules have IPv6 equivalents.

❓ **Mini-check**

<details>
<summary>How does traceroute discover routers?</summary>
<p>It sends probes with TTL 1, 2, 3 and so on. A router that reduces TTL to zero discards the probe and normally returns ICMP Time Exceeded, which reveals its address.</p>
</details>

### Layer 2 — Data Link

💡 **Analogy:** the local courier who knows the houses on one street.

- **PDU:** Frame
- **Responsibilities:** framing, MAC addressing, media access, error detection (FCS/CRC). It delivers only across one link or broadcast domain.
- **Protocols and standards:** Ethernet (IEEE 802.3), Wi-Fi (802.11), VLAN tagging (802.1Q), Spanning Tree, 802.1X (EtherType 0x888E), PPP (RFC 1661), LLDP.
- **ARP** (RFC 826, EtherType 0x0806) resolves IPv4 addresses to MAC addresses. IPv6 uses Neighbor Discovery (RFC 4861) instead.
- **Devices and components:** switches, bridges, wireless access points, network interface cards (L1 and L2).
- **Encapsulation:** adds a 14-byte Ethernet header and a 4-byte FCS. A router removes the frame and builds a new one for the next link.

> **Exam Tip:** ARP is often called "layer 2.5". It maps an L3 address to an L2 address. Most exams place it at L2, and some in TCP/IP's Internet layer. Follow your syllabus.

🔴 **ATTACK SURFACE**

- **ARP spoofing / poisoning** for man-in-the-middle (arpspoof, Ettercap, bettercap).
- MAC flooding (macof), MAC spoofing, rogue DHCP (an L7 protocol abused on the local segment).
- VLAN hopping by switch spoofing or double tagging; STP root takeover (Yersinia).
- Wi-Fi deauthentication and evil twin (aircrack-ng).
- **KRACK, CVE-2017-13077** (WPA2 key reinstallation); **FragAttacks, CVE-2020-24588**.

🛡️ **DEFENSIVE CONTROLS**

- DHCP snooping plus Dynamic ARP Inspection; IPv6 RA-Guard (RFC 6105).
- Port security, 802.1X, BPDU Guard.
- Disable trunk negotiation; use an unused native VLAN; shut unused ports.
- WPA3, Protected Management Frames (802.11w).

🧠 **Pro Tip:** One MAC address suddenly claiming the gateway IP is a strong ARP-poisoning signal. Alert with arpwatch or switch logs.

❓ **Mini-check**

<details>
<summary>1. Why does ARP spoofing work?</summary>
<p>Classic ARP has no authentication. Many hosts update their cache from replies they did not properly verify, including unsolicited ones.</p>
</details>

<details>
<summary>2. Can ARP spoofing be done from another network across a router?</summary>
<p>Not directly. ARP is not routed, so the attacker needs a presence in the same broadcast domain.</p>
</details>

### Layer 1 — Physical

💡 **Analogy:** the roads and trucks that move the mail.

- **PDU:** Bits (on the medium, symbols)
- **Responsibilities:** voltages, light pulses, radio signals, connectors, bit rate, line coding, modulation.
- **Standards:** the PHY parts of IEEE 802.3 and 802.11, DSL, SONET/SDH, Bluetooth radio. There are no port or protocol numbers here.
- **Devices and components:** cables (copper, fiber), hubs, repeaters, transceivers, antennas, media converters.
- **Encapsulation:** no addressed header. It adds synchronization signals (for Ethernet, a preamble and start frame delimiter) and encodes bits into signals.

🔴 **ATTACK SURFACE**

- Passive or inline wiretaps; fiber tapping.
- Radio jamming and interception (software-defined radio).
- Rogue devices such as USB network implants; cable cutting; hardware theft.

🛡️ **DEFENSIVE CONTROLS**

- Locked racks and rooms, cameras, visitor control, port blockers.
- Asset inventory and rogue-device sweeps; link-down alerts.
- Encrypt traffic above L1, or use MACsec (IEEE 802.1AE, which operates at L2).

🧠 **Pro Tip:** A link that drops and returns outside maintenance hours deserves a physical inspection. It may be a bad cable, or someone inserting a tap.

❓ **Mini-check**

<details>
<summary>Why does a hub make sniffing easier than a switch?</summary>
<p>A hub repeats every signal to all ports. A switch normally forwards a known unicast frame only to the destination port.</p>
</details>

---

## 3. The TCP/IP Model (4 Layers)

The TCP/IP model describes the protocols the internet runs on. RFC 1122 defines the host requirements using four layers: Application, Transport, Internet and Link.

| TCP/IP layer | OSI layers | PDU | Examples |
|---|---|---|---|
| Application | 7, 6, 5 | Message / data | HTTP, DNS, TLS, SSH |
| Transport | 4 | Segment / datagram | TCP, UDP |
| Internet | 3 | Packet | IPv4, IPv6, ICMP |
| Network Access (Link) | 2, 1 | Frame / bits | Ethernet, Wi-Fi, ARP |

> **Exam Tip:** Some textbooks teach a five-layer hybrid (Application, Transport, Network, Link, Physical). RFC 1122 has four.

### Application Layer (OSI 5–7)

💡 **Analogy:** writing, translating and managing the whole correspondence.

- **PDU:** Data or message
- **Responsibilities:** application logic, data format, encryption and session handling, all left to the application and its libraries.
- **Protocols:** HTTP (80, 443), DNS (53), SSH (22), SMTP (25, 587), IMAPS (993), LDAP/LDAPS (389/636), RDP (3389), NTP (UDP 123).
- **Devices:** end hosts, proxies, WAFs, API gateways.
- **Encapsulation:** builds the message, optionally protects it with TLS, then writes it to a socket. TCP gives the application a byte stream, so the application must mark its own message boundaries.

🔴 **ATTACK SURFACE:** injection, authentication abuse, DNS tunneling, command-and-control over HTTPS, vulnerable libraries (Burp Suite, sqlmap, Metasploit).

🛡️ **DEFENSIVE CONTROLS:** secure development, MFA, WAF, TLS, egress proxy, central logging and EDR.

🧠 **Pro Tip:** Because three OSI layers collapse here, ask which part failed: the certificate, the session token or the business logic.

❓ **Mini-check**

<details>
<summary>Which OSI layers does the TCP/IP Application layer cover?</summary>
<p>Layers 5 (Session), 6 (Presentation) and 7 (Application).</p>
</details>

### Transport Layer (OSI 4)

💡 **Analogy:** choosing tracked delivery or a quick postcard.

- **PDU:** Segment or datagram
- **Responsibilities:** ports, multiplexing, and (for TCP) reliable ordered delivery.
- **Protocols:** TCP (6), UDP (17), SCTP (132); QUIC over UDP.
- **Devices:** stateful firewalls, L4 load balancers, host socket stack.
- **Encapsulation:** TCP splits the byte stream into segments no larger than the MSS. On Ethernet with a 1500-byte MTU and no options, IPv4 MSS is 1460.

A connection is identified by the protocol, source IP, source port, destination IP and destination port (the **5-tuple**).

🔴 **ATTACK SURFACE:** SYN flood, scanning, RST injection, UDP amplification (Nmap, hping3).

🛡️ **DEFENSIVE CONTROLS:** SYN cookies, default-deny rules, rate limits, flow monitoring.

🧠 **Pro Tip:** `ss -tulpn` shows listening sockets and their processes. Compare it with what you expect to be exposed.

❓ **Mini-check**

<details>
<summary>Is UDP useless when data must arrive reliably?</summary>
<p>No. A higher layer can add reliability. QUIC does this over UDP, with streams, acknowledgments, retransmission and built-in TLS 1.3.</p>
</details>

### Internet Layer (OSI 3)

💡 **Analogy:** the national addressing and routing system.

- **PDU:** Packet
- **Responsibilities:** best-effort, host-to-host delivery across networks. No delivery guarantee.
- **Protocols:** IPv4, IPv6, ICMP (1), ICMPv6 (58), IGMP (2), IPsec (50, 51).
- **Devices:** routers, L3 switches, VPN gateways.
- **Encapsulation:** places the transport PDU inside an IP packet; the Protocol (IPv4) or Next Header (IPv6) field says what is inside.

🔴 **ATTACK SURFACE:** spoofing, route hijacking, ICMP tunneling, fragmentation abuse (Scapy).

🛡️ **DEFENSIVE CONTROLS:** anti-spoofing filters, ACLs, segmentation, RPKI, IPsec.

🧠 **Pro Tip:** A source IP address is a claim, not proof of identity. Be careful with attribution and IP-based trust.

❓ **Mini-check**

<details>
<summary>Which IPv4 field tells the receiver to pass the payload to TCP?</summary>
<p>The Protocol field, with value 6.</p>
</details>

### Network Access (Link) Layer (OSI 1–2)

💡 **Analogy:** the courier, vehicle and road for the next leg only.

- **PDU:** Frame, then bits
- **Responsibilities:** moving IP packets across one physical link.
- **Protocols:** Ethernet, Wi-Fi, ARP, PPP, 802.1Q. RFC 894 defines IP over Ethernet.
- **Devices:** network cards, switches, access points, cables.
- **Encapsulation:** wraps the packet in a frame. The EtherType identifies the payload: `0x0800` IPv4, `0x0806` ARP, `0x86DD` IPv6, `0x8100` VLAN tag.

🔴 **ATTACK SURFACE:** ARP spoofing, rogue DHCP, evil twin, taps (bettercap, aircrack-ng).

🛡️ **DEFENSIVE CONTROLS:** 802.1X, DHCP snooping, Dynamic ARP Inspection, WPA3, physical security.

🧠 **Pro Tip:** MAC addresses are easy to change. MAC filtering alone is not authentication.

❓ **Mini-check**

<details>
<summary>Do MAC addresses stay the same from your laptop to a remote web server?</summary>
<p>No. Frames are rebuilt at every routed hop. IP addresses normally stay the same end to end, except where NAT or a proxy changes them.</p>
</details>

---

## 4. OSI vs TCP/IP — Side-by-Side Comparison

```
      OSI                          TCP/IP
  +----------------+          +------------------+
  | 7 Application  |          |                  |
  | 6 Presentation |  ------> |  Application     |
  | 5 Session      |          |                  |
  +----------------+          +------------------+
  | 4 Transport    |  ------> |  Transport       |
  +----------------+          +------------------+
  | 3 Network      |  ------> |  Internet        |
  +----------------+          +------------------+
  | 2 Data Link    |  ------> |  Network Access  |
  | 1 Physical     |          |                  |
  +----------------+          +------------------+
```

| Aspect | OSI | TCP/IP |
|---|---|---|
| Layers | 7 | 4 (RFC 1122) |
| Origin | ISO standardization | ARPANET and the IETF |
| Nature | Conceptual reference | Built around working protocols |
| Session and presentation | Separate layers | Part of Application |
| Protocol fit | Sometimes ambiguous | Matches internet protocols closely |
| Main strength | Precise vocabulary | Practical implementation |

| Real-world situation | Model people use | Why |
|---|---|---|
| Troubleshooting | OSI numbers | "It's a layer 2 problem" is quick and clear |
| Writing network software | TCP/IP | Matches sockets and the OS stack |
| Reading RFCs | TCP/IP | IETF terminology |
| CCNA | Both | Mapping questions are common |
| CISSP | Mostly OSI, plus TCP/IP mapping | Classifying attacks and controls |
| OSCP | TCP/IP in practice | Hands-on enumeration and exploitation |
| Product descriptions | OSI | "L4 load balancer", "L7 firewall" |

---

## 5. Encapsulation & De-encapsulation Walkthrough

> **Beginner Note:** Encapsulation is putting an envelope inside a bigger envelope. Each layer adds its own label and does not need to understand what is inside.

**Scenario:** you request `https://example.com/`. To keep it readable, this example uses HTTP/1.1 over TLS over TCP. Browsers often use HTTP/2 or HTTP/3. Addresses are illustrative.

| Item | Value |
|---|---|
| Client | 192.168.1.10, MAC `02:00:00:00:00:10` |
| Home router | 192.168.1.1, MAC `02:00:00:00:00:01` |
| Router public IP | 198.51.100.25 |
| Server (stand-in address) | 203.0.113.10 |

### Before the request is sent

```
1. DHCP (earlier)  : client learns IP, mask, gateway, DNS resolver
2. DNS             : "A / AAAA for example.com?"  -> server IP
3. Routing lookup  : server is off-subnet -> send via 192.168.1.1
4. ARP             : "Who has 192.168.1.1?"       -> router MAC
   (ARP happens before step 2 if the resolver is reached via the router)
5. TCP handshake   : SYN -> SYN,ACK -> ACK to port 443
6. TLS 1.3         : ClientHello (SNI=example.com) -> ServerHello,
                     certificate, Finished -> client Finished
```

### Down the stack

```
L7  HTTP request (72 bytes)
    GET / HTTP/1.1
    Host: example.com
    User-Agent: curl/8.0
    Accept: */*

L6  TLS 1.3 record (94 bytes)
    +-----------------+---------------------------------------+
    | TLS header 5 B  | Encrypted: HTTP 72 + type 1 + tag 16  |
    | type=23         |                                       |
    | version=0x0303  |                                       |
    | length=89       |                                       |
    +-----------------+---------------------------------------+

L4  TCP segment (126 bytes)
    +------------------------------+--------------------------+
    | TCP header 32 B              | TLS record 94 B          |
    | src=51514  dst=443           |                          |
    | seq=S  ack=A  flags=PSH,ACK  |                          |
    | window, checksum, timestamps |                          |
    +------------------------------+--------------------------+

L3  IPv4 packet (146 bytes)
    +------------------------------+--------------------------+
    | IPv4 header 20 B             | TCP segment 126 B        |
    | ver=4 IHL=5 total=146        |                          |
    | DF=1  TTL=64  protocol=6     |                          |
    | header checksum              |                          |
    | src=192.168.1.10             |                          |
    | dst=203.0.113.10             |                          |
    +------------------------------+--------------------------+

L2  Ethernet frame (164 bytes)
    +----------------------+---------------------+-----------+
    | Ethernet header 14 B | IPv4 packet 146 B   | FCS 4 B   |
    | dst=02:00:00:00:00:01|                     | CRC-32    |
    | src=02:00:00:00:00:10|                     |           |
    | type=0x0800          |                     |           |
    +----------------------+---------------------+-----------+

L1  Preamble + start delimiter, then the frame as signals
```

`S` and `A` stand for the sequence and acknowledgment numbers. Capture tools often show no FCS because the network card handles it.

### Across the network

```
[Browser] 192.168.1.10
    | frame: client MAC -> router MAC
[Switch]  forwards by destination MAC
    |
[Home router]  removes frame; TTL 64 -> 63
    |          NAT: 192.168.1.10:51514 -> 198.51.100.25:40001
    |          recalculates IP and TCP checksums; builds new frame
[ISP and internet routers]  route by destination IP; TTL decreases
    |
[Server network]  firewall / load balancer -> 203.0.113.10
    |
[Server]
    L1 signals -> bits
    L2 check FCS, match MAC, read EtherType 0x0800, strip frame
    L3 verify header, match IP, read protocol 6, strip IP
    L4 match 5-tuple, check sequence, ACK, reassemble stream
    L6 verify tag and decrypt TLS record
    L7 web server parses "GET /" and builds the response
```

| Stays the same end to end | Changes on the way |
|---|---|
| TLS payload (unless a proxy terminates TLS) | MAC addresses (every routed hop) |
| Destination IP and port (without DNAT or a proxy) | TTL and IPv4 checksum (every router) |
| HTTP content | Source IP and port (at NAT) |

<details>
<summary>Deep dive: what can an observer on the path see?</summary>
<ul>
<li><strong>Visible:</strong> IP addresses, ports, packet sizes, timing, and usually the server name in the ClientHello. Plain DNS also reveals the name.</li>
<li><strong>Protected by TLS:</strong> URL path, HTTP headers, cookies and body.</li>
<li><strong>Local network only:</strong> your real MAC address.</li>
<li><strong>Note:</strong> modern ClientHello messages with post-quantum key shares can span more than one TCP segment, so detection tools must reassemble streams.</li>
</ul>
</details>

---

## 6. Cybersecurity Layer Map (The Core Deliverable)

ATT&CK IDs refer to Enterprise techniques. ATT&CK changes between releases (v19 split Defense Evasion into Stealth and Defense Impairment), so confirm mappings on the site.

| Layer | Attack examples | Tool examples | Detection signals | Mitigations | Relevant frameworks |
|---|---|---|---|---|---|
| L7 Application | SQLi, XSS, RCE | Burp Suite, ZAP, sqlmap | WAF hits, 4xx/5xx spikes, odd child processes | Secure code, patching, WAF | ATT&CK T1190; OWASP Top 10; NIST SP 800-95 |
| L7 Application | DNS tunneling, web C2 | iodine, C2 frameworks | Long random labels, regular beaconing | DNS filtering, egress proxy | ATT&CK T1071.001, T1071.004, T1572; NIST SP 800-81 |
| L7 Application | Phishing, credential stuffing | GoPhish, Hydra | Failed-login bursts, unusual sign-ins | MFA, DMARC, rate limits | ATT&CK T1566, T1110; NIST SP 800-63 |
| L6 Presentation | Downgrade, weak TLS, deserialization | testssl.sh, sslyze, ysoserial | Old TLS versions, certificate warnings, parser crashes | TLS 1.2/1.3, HSTS, schema validation | OWASP A04 and A08 (2025); NIST SP 800-52 |
| L5 Session | Session theft, SMB relay | Responder, Impacket | Token reused from new IP, NTLM from unusual hosts | SMB signing, token rotation and revocation | ATT&CK T1539, T1557.001, T1563; OWASP A07 |
| L4 Transport | SYN flood | hping3 | Many SYN-RECEIVED sockets, low handshake completion | SYN cookies, DDoS protection | ATT&CK T1499.001; NIST SP 800-61 |
| L4 Transport | Port scan | Nmap, masscan | One source touching many ports or hosts | Default-deny, minimal services | ATT&CK T1046, T1595; NIST SP 800-41 |
| L3 Network | Amplification, spoofing | Scapy | Flow spikes, unsolicited replies | BCP 38, scrubbing, ACLs | ATT&CK T1498.002; NIST SP 800-41 |
| L3 Network | BGP hijack, ICMP tunnel | ptunnel-ng | Unexpected route origin, large or frequent echo payloads | RPKI, prefix filters, egress rules | ATT&CK T1095; NIST SP 800-189 |
| L2 Data Link | ARP or DHCP spoofing | bettercap, Ettercap | IP-to-MAC changes, unknown DHCP server | DAI, DHCP snooping, 802.1X | ATT&CK T1557.002, T1557.003; NIST SP 800-215 |
| L2 Data Link | Evil twin, deauth, sniffing | aircrack-ng, Wireshark | Duplicate SSID, deauth bursts | WPA3, PMF, wireless IDS | ATT&CK T1557.004, T1040; NIST SP 800-153 |
| L1 Physical | Tap, implant, jamming | Network taps, SDR | Link flaps, new device, noise rise | Locks, inventory, port control | ATT&CK T1200; NIST SP 800-53 PE family |

### Defense-in-depth checklist

- [ ] L1: network rooms locked, unused wall ports disabled
- [ ] L2: 802.1X, DHCP snooping and ARP inspection enabled
- [ ] L3: segmentation and anti-spoofing filters in place
- [ ] L4: default-deny firewall, listening ports reviewed
- [ ] L5–L6: session revocation tested, old TLS disabled
- [ ] L7: patching, MFA, WAF and central logs

🧠 **Pro Tip:** For each row, ask "which log would show this?" A control you cannot observe is hard to trust.

---

## 7. Troubleshooting by Layer

### Methodology

| Approach | Direction | Use when |
|---|---|---|
| Bottom-up | L1 → L7 | Nothing works; new cabling or device |
| Top-down | L7 → L1 | One application fails; others work |
| Divide and conquer | Start at L3 | You want to halve the search quickly |

Change one thing at a time, record what you observed, and retest.

### Commands by layer

| Layer | Question | Commands (Linux unless noted) |
|---|---|---|
| L1 | Is there a link? | `ip link`, `ethtool eth0`, `iw dev wlan0 link` |
| L2 | Can I resolve the neighbor? | `ip neigh`, `arp -a`, `tcpdump -eni eth0 arp` |
| L3 | Do I have an address and route? | `ip a`, `ip route`, `ping`, `traceroute` (Windows: `ipconfig`, `tracert`) |
| L4 | Is the port reachable and listening? | `ss -tulpn`, `netstat -ano` (Windows), `nc -vz host 443` |
| L5–L6 | Does the secure session start? | `openssl s_client -connect example.com:443 -servername example.com` |
| L7 | Does the service answer correctly? | `curl -v https://example.com`, `nslookup example.com`, `dig example.com` |
| All | What is on the wire? | `sudo tcpdump -ni any port 443 -w capture.pcap`, Wireshark |

Replace `eth0` and `wlan0` with your interface names.

### Useful Wireshark display filters

| Goal | Filter |
|---|---|
| New TCP connection attempts | `tcp.flags.syn == 1 && tcp.flags.ack == 0` |
| Resets | `tcp.flags.reset == 1` |
| Retransmissions | `tcp.analysis.retransmission` |
| Possible duplicate IP / ARP spoofing | `arp.duplicate-address-detected` |
| DNS errors | `dns.flags.rcode != 0` |
| TLS server names | `tls.handshake.extensions_server_name` |
| Wi-Fi deauthentication (monitor mode) | `wlan.fc.type_subtype == 0x000c` |

### Decision tree

```
                  "I can't reach the website"
                              |
                   Is the link up? (ip link)
                    |                     |
                   NO                    YES
          Check cable / Wi-Fi             |
                               Valid IP and route? (ip a, ip route)
                                  |                    |
                                 NO                   YES
                           Check DHCP / config         |
                                         Ping gateway replies, or MAC
                                         appears in ip neigh?
                                           |               |
                                          NO              YES
                                   Check VLAN, ARP        |
                                             Ping a known public IP
                                               |             |
                                             FAIL           OK
                                     traceroute; check       |
                                     routing / ISP     Does the name resolve?
                                     (ICMP may be        |            |
                                      blocked)          NO           YES
                                                    Check DNS         |
                                                              TCP 443 connects?
                                                               |          |
                                                              NO         YES
                                                       Firewall or        |
                                                       service down   TLS OK?
                                                                      |      |
                                                                     NO     YES
                                                              Cert, clock,  Read HTTP
                                                              versions      status, logs
```

⚠️ A failed ping does not prove a host is down. Many networks filter ICMP, so also test the actual service port.

<details>
<summary>Deep dive: reading curl -v by layer</summary>
<ul>
<li><code>Could not resolve host</code>: DNS.</li>
<li><code>Connection refused</code>: host answered with a reset; check the service and port.</li>
<li><code>Connection timed out</code>: packets or replies are being lost or filtered.</li>
<li><code>SSL certificate problem</code>: TLS trust, expiry, name or interception.</li>
<li><code>HTTP 403</code> or <code>500</code>: the network path works; investigate the application.</li>
</ul>
</details>

---

## 8. Interactive Quiz

Score one point per question.

### Beginner

<details>
<summary>Q1. How many layers do the OSI and TCP/IP (RFC 1122) models have?</summary>
<p><strong>Answer:</strong> 7 and 4. TCP/IP groups OSI 5 to 7 into Application and OSI 1 to 2 into Link.</p>
</details>

<details>
<summary>Q2. What is the PDU at OSI Layer 2?</summary>
<p><strong>Answer:</strong> A frame. It carries MAC addresses and usually an FCS for error detection.</p>
</details>

<details>
<summary>Q3. Which device mainly forwards traffic using IP addresses?</summary>
<p><strong>Answer:</strong> A router (or L3 switch). An ordinary L2 switch forwards by MAC address.</p>
</details>

<details>
<summary>Q4. TCP or UDP: which sets up a connection with a handshake?</summary>
<p><strong>Answer:</strong> TCP, using SYN, SYN/ACK and ACK. UDP sends without a transport handshake.</p>
</details>

<details>
<summary>Q5. What does DNS do?</summary>
<p><strong>Answer:</strong> It maps names to records such as IPv4 (A) and IPv6 (AAAA) addresses.</p>
</details>

### Intermediate

<details>
<summary>Q6. Which IP protocol numbers belong to ICMP, TCP, UDP and ESP?</summary>
<p><strong>Answer:</strong> 1, 6, 17 and 50. These are protocol numbers, not ports.</p>
</details>

<details>
<summary>Q7. Scenario: ping to 1.1.1.1 works, but ping example.com says the name cannot be resolved. Where do you look first?</summary>
<p><strong>Answer:</strong> DNS (Application layer). IP connectivity works, so check the configured resolver and test with <code>nslookup</code> or <code>dig</code>.</p>
</details>

<details>
<summary>Q8. What changes when a router forwards an IPv4 packet without NAT?</summary>
<p><strong>Answer:</strong> The source and destination MAC addresses (new frame), the TTL and the IP header checksum. The IP addresses stay the same.</p>
</details>

<details>
<summary>Q9. Scenario: in Wireshark you see repeated SYN packets to one port and no reply. Which layer, and what are likely causes?</summary>
<p><strong>Answer:</strong> Transport (L4). A firewall may be dropping packets, the host may be down, or the return path may be broken. A closed port would normally send RST.</p>
</details>

<details>
<summary>Q10. Why is an L2 switch not enough to stop sniffing on a LAN?</summary>
<p><strong>Answer:</strong> Attackers can redirect traffic with ARP or DHCP spoofing, or try to overflow the MAC table. Use DHCP snooping, ARP inspection, port security and end-to-end encryption.</p>
</details>

### Advanced and security

<details>
<summary>Q11. Scenario: Wireshark shows ARP replies saying 192.168.1.1 is at a new MAC, sent repeatedly without requests. What is happening?</summary>
<p><strong>Answer:</strong> Likely ARP poisoning (L2) aimed at intercepting gateway traffic. Rule out gateway failover or hardware replacement, then locate the switch port for that MAC and isolate it.</p>
</details>

<details>
<summary>Q12. How do SYN cookies help against a SYN flood?</summary>
<p><strong>Answer:</strong> The server encodes connection information in its initial sequence number and avoids keeping full half-open state. It builds the connection only when a valid ACK returns. They do not help if the flood saturates the link itself.</p>
</details>

<details>
<summary>Q13. Scenario: one host sends hundreds of TXT queries with long random subdomains of a single domain. What do you suspect?</summary>
<p><strong>Answer:</strong> DNS tunneling (L7), used for command-and-control or data theft. Check the process on the host, the domain's reputation and data volume. Some security products also generate unusual queries, so verify before blocking.</p>
</details>

<details>
<summary>Q14. HTTPS is enabled. Which of these does it prevent: SQL injection, passive reading of cookies in transit, SYN flood?</summary>
<p><strong>Answer:</strong> Only passive reading of cookies in transit. SQL injection is an application flaw, and a SYN flood targets TCP before TLS starts.</p>
</details>

<details>
<summary>Q15. How does VLAN double tagging work, and what limits it?</summary>
<p><strong>Answer:</strong> The attacker sends a frame with two 802.1Q tags. The first switch strips the outer tag, which matches the trunk's native VLAN, and the next switch acts on the inner tag. It is one-way, and requires the attacker's access VLAN to equal the native VLAN. Use an unused native VLAN or tag it.</p>
</details>

| Score | Next step |
|---|---|
| 0–7 | Reread sections 1 to 3 |
| 8–11 | Redo section 5 and Labs 2 to 4 |
| 12–15 | Practice sections 6 and 7 on real captures |

---

## 9. Hands-On Labs (Optional)

⚠️ Capture only your own traffic or traffic you are authorized to see. Do not scan college, office or ISP systems without written permission. Captures can contain secrets, so check them before sharing.

### Lab 1 — Find your addresses and path (L2–L3)

```bash
ip a
ip route
ip neigh
ping -c 4 1.1.1.1
traceroute example.com
```

Windows: `ipconfig /all`, `route print`, `arp -a`, `ping 1.1.1.1`, `tracert example.com`.

**Expected:** your private IP and MAC, a default gateway, and the gateway's MAC in the neighbor table. Traceroute lists hops; `*` means no reply arrived, which is not always a fault.

- [ ] I identified one L2 address and one L3 address

### Lab 2 — Watch ARP and ICMP (L2–L3)

1. Start Wireshark on your active interface.
2. Use the filter `arp || icmp`.
3. Ping your gateway.

**Expected:** ICMP echo request (type 8) and reply (type 0). You see ARP only if the MAC was not cached. In Ethernet view, the EtherType is `0x0806` for ARP and `0x0800` for IPv4.

- [ ] I found the MAC addresses, IP addresses and TTL

### Lab 3 — DNS and the TCP handshake (L4 and L7)

1. Capture with the filter `dns || tcp.port == 443`.
2. Run `nslookup example.com`, then `curl --http1.1 https://example.com`.

**Expected:** a DNS query and response (usually UDP 53), then SYN, SYN/ACK, ACK to port 443. Browsers or systems using encrypted DNS may show no port 53 traffic.

- [ ] I matched the DNS answer to the destination IP

### Lab 4 — Inspect TLS and HTTP (L6–L7)

```bash
curl -v --http1.1 https://example.com -o /dev/null
```

On Windows, use `curl.exe` and `-o NUL`.

**Expected:** name resolution, TCP connection, TLS version and certificate details, the request lines (`>`), and the status and headers (`<`). In Wireshark you see the ClientHello, but not the HTTP text. Some Windows builds of curl print fewer TLS details.

- [ ] I can point to where L4 ends and TLS begins

### Lab 5 — A polite port scan (L4 and L7)

The Nmap project provides `scanme.nmap.org` for testing Nmap. Keep it light, and do not attempt exploitation, brute force or flooding.

```bash
nmap -p 22,80,443 scanme.nmap.org
nmap -sV -p 22,80 scanme.nmap.org
```

**Expected:** each port is reported as open, closed or filtered. Results can change over time. `-sV` probes services at L7 to identify software. Capture it and compare how open and closed ports answer.

- [ ] I explained each port state using TCP flags

---

## 10. Quick-Reference Cheat Sheet

### Layers at a glance

| # | OSI layer | TCP/IP | PDU | Protocols | Devices | Attacks |
|---|---|---|---|---|---|---|
| 7 | Application | Application | Data | HTTP, DNS, SMTP, SSH | WAF, proxy | Injection, phishing |
| 6 | Presentation | Application | Data | TLS, UTF-8, ASN.1 | TLS terminator | Downgrade, deserialization |
| 5 | Session | Application | Data | RPC, SMB, SOCKS | Session gateway | Hijacking, relay |
| 4 | Transport | Transport | Segment / datagram | TCP, UDP, SCTP | Stateful firewall | SYN flood, scan |
| 3 | Network | Internet | Packet | IP, ICMP, IPsec | Router | Spoofing, route hijack |
| 2 | Data Link | Link | Frame | Ethernet, Wi-Fi, ARP | Switch, AP | ARP spoof, evil twin |
| 1 | Physical | Link | Bits | PHY standards | Cable, hub | Tap, jamming |

### Common ports

| Port | Service | Port | Service |
|---|---|---|---|
| 20/21 TCP | FTP | 161/162 UDP | SNMP |
| 22 TCP | SSH, SFTP | 389 TCP/UDP | LDAP |
| 23 TCP | Telnet (avoid) | 443 TCP/UDP | HTTPS, HTTP/3 |
| 25 TCP | SMTP | 445 TCP | SMB |
| 53 TCP/UDP | DNS | 587 TCP | Mail submission |
| 67/68 UDP | DHCP | 636 TCP | LDAPS |
| 69 UDP | TFTP | 853 TCP/UDP | DNS over TLS / QUIC |
| 80 TCP | HTTP | 993 TCP | IMAPS |
| 88 TCP/UDP | Kerberos | 995 TCP | POP3S |
| 110 TCP | POP3 | 1433 TCP | Microsoft SQL Server |
| 123 UDP | NTP | 3306 TCP | MySQL |
| 135 TCP | MS-RPC | 3389 TCP/UDP | RDP |
| 139 TCP | NetBIOS session | 5432 TCP | PostgreSQL |
| 143 TCP | IMAP | 6379 TCP | Redis |

### IP protocol numbers

| No. | Protocol | No. | Protocol |
|---|---|---|---|
| 1 | ICMP | 50 | ESP |
| 2 | IGMP | 51 | AH |
| 6 | TCP | 58 | ICMPv6 |
| 17 | UDP | 89 | OSPF |
| 41 | IPv6 encapsulation | 132 | SCTP |
| 47 | GRE | | |

### Mnemonics

| Order | Phrase |
|---|---|
| OSI L1 → L7 | **P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way |
| OSI L7 → L1 | **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing |
| TCP/IP top → bottom | **A** **T**iny **I**nternet **L**ink |
| PDUs L4 → L1 | **S**ome **P**eople **F**ear **B**irthdays |

---

## 11. Glossary

| Term | Definition |
|---|---|
| ACL | Ordered rules that permit or deny traffic. |
| AEAD | Encryption that also verifies integrity. |
| ARP | Resolves an IPv4 address to a MAC address on the local link. |
| Attack surface | All points where an attacker can try to interact with a system. |
| BGP | Routing protocol that exchanges reachability between autonomous systems. |
| Broadcast domain | Set of devices that receive each other's L2 broadcasts. |
| CIDR | Prefix notation for IP address blocks, such as /24. |
| CVE | Public identifier for a specific vulnerability. |
| DHCP | Automatically assigns network configuration to hosts. |
| DNS | Distributed naming system that maps names to records. |
| Encapsulation | Wrapping data with a lower layer's header and trailer. |
| De-encapsulation | Removing those wrappers at the receiver. |
| Default gateway | Router used to reach destinations outside the local network. |
| DMZ | Segmented zone for services exposed to untrusted networks. |
| EtherType | Frame field identifying the payload protocol. |
| Firewall | Control that filters traffic according to policy. |
| FCS | Frame trailer used to detect transmission errors. |
| IDS | System that detects suspicious activity and alerts. |
| IPS | Inline system that can block detected activity. |
| IPsec | Protocol suite that protects IP traffic. |
| MAC address | Link-layer interface identifier. |
| MITM | Attacker positioned to read or alter communication between parties. |
| MSS | Largest TCP payload a host is willing to receive in one segment. |
| MTU | Largest layer 3 packet a link can carry without fragmentation. |
| NAT | Rewrites IP addresses, and often ports, at a boundary. |
| NIC | Network interface card. |
| PDU | Unit of data named at a particular layer. |
| Port | 16-bit number that identifies a transport endpoint. |
| QUIC | Encrypted, multiplexed transport protocol over UDP. |
| RFC | Document in the internet standards and technical series. |
| Segmentation | Dividing a network to limit access and spread; also TCP splitting data. |
| SNI | TLS field naming the server the client wants. |
| Socket | Software endpoint used for network communication. |
| Spoofing | Forging an identity such as an address or name. |
| TLS | Protocol providing confidentiality, integrity and peer authentication. |
| TTL | IPv4 hop limit that prevents endless forwarding. |
| VLAN | Logical L2 network, separate from physical wiring. |
| WAF | Filter that inspects and controls web requests. |

---

## 12. Further Reading

### RFCs

| RFC | Topic |
|---|---|
| [RFC 791](https://www.rfc-editor.org/rfc/rfc791) | IPv4 |
| [RFC 793](https://www.rfc-editor.org/rfc/rfc793) | Original TCP (historical; obsoleted by 9293) |
| [RFC 9293](https://www.rfc-editor.org/rfc/rfc9293) | Current TCP specification |
| [RFC 768](https://www.rfc-editor.org/rfc/rfc768) | UDP |
| [RFC 826](https://www.rfc-editor.org/rfc/rfc826) | ARP |
| [RFC 1122](https://www.rfc-editor.org/rfc/rfc1122) | Internet host requirements |
| [RFC 8200](https://www.rfc-editor.org/rfc/rfc8200) | IPv6 |
| [RFC 9846](https://www.rfc-editor.org/rfc/rfc9846) | TLS 1.3 (July 2026; obsoletes RFC 8446) |

### Security guidance

- [NIST SP 800-41 Rev. 1](https://csrc.nist.gov/pubs/sp/800/41/r1/final): firewalls and firewall policy (2009; concepts still useful, examples dated).
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework)
- [MITRE ATT&CK](https://attack.mitre.org/): start with [Discovery](https://attack.mitre.org/tactics/TA0007/), [Network Service Discovery](https://attack.mitre.org/techniques/T1046/), [Network Sniffing](https://attack.mitre.org/techniques/T1040/) and [Adversary-in-the-Middle](https://attack.mitre.org/techniques/T1557/).
- [OWASP Top Ten](https://owasp.org/www-project-top-ten/)

### Tools

- [Wireshark documentation](https://www.wireshark.org/docs/)
- [Nmap reference guide](https://nmap.org/book/man.html)

### Books

- W. Richard Stevens and Kevin Fall, *TCP/IP Illustrated, Volume 1*.
- Andrew Tanenbaum and co-authors, *Computer Networks*.
- James Kurose and Keith Ross, *Computer Networking: A Top-Down Approach*.

---

**Final challenge:** open one packet capture and, for a single HTTPS connection, name the field at each layer that tells the receiver what to do next.

<details>
<summary>Show one good answer</summary>
<p>EtherType (go to IPv4), IPv4 Protocol (go to TCP), TCP destination port and connection tuple (go to this socket), TLS content type (handle the record), and the HTTP method and path (handle the request). In TLS 1.3 the true content type of protected records is inside the encryption.</p>
</details>
