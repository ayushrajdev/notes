# Computer Networking Guide - Complete Reference

## Table of Contents
1. [Introduction & Fundamentals](#introduction--fundamentals)
2. [Internet Architecture](#internet-architecture)
3. [IP Addressing](#ip-addressing)
4. [Domain Names & DNS](#domain-names--dns)
5. [Protocols & Communication](#protocols--communication)
6. [Network Devices](#network-devices)
7. [Network Types](#network-types)
8. [Networking Setup & Configuration](#networking-setup--configuration)
9. [Security](#security)
10. [OSI Model & Topology](#osi-model--topology)
11. [Remote Access & File Transfer](#remote-access--file-transfer)

---

## Introduction & Fundamentals

### Why Learn Computer Networking?

Understanding computer networking is essential for developers, system administrators, and DevOps engineers. It acts as the backbone of modern applications and services.

**Key Benefits:**

- **Efficient Architecture:** Design robust communication between frontend and backend, optimize data flow, reduce latency
- **Troubleshooting:** Use tools like ping, traceroute, netstat to diagnose network issues
- **Security:** Implement HTTPS, firewalls, VPNs, TLS to prevent DDoS and other attacks
- **Scaling:** Deploy load balancers, CDNs, and DNS solutions across the globe
- **Cloud Operations:** Leverage AWS, Azure, GCP and manage containerized deployments

### Core Concepts

**Network:** A group of interconnected devices (computers, servers, printers, smartphones) linked together to share data and resources.

**Computer Networking:** The study of how computers and devices communicate, share files, access the internet, and use shared resources.

**Data Flow:** Transfer of information as bits (0s and 1s) represented by:
- Electrical pulses (copper cables)
- Light pulses (optical fiber)
- Radio wave modulation (Wi-Fi, Bluetooth)

---

## Internet Architecture

### How Internet Comes to Our Home

The internet journey follows this path:

**1. Content Origin - Data Centers**
- Websites, videos, and apps are hosted in data centers
- These are massive server farms distributed globally
- Examples: YouTube videos in Google data centers

**2. Long Distance Transmission**
- **Submarine Fiber Optic Cables:** Run underwater connecting continents (99% of international traffic)
- **Satellites:** Backup for remote areas and emergencies

**3. Internet Backbone - Tier 1 ISPs**
- Global internet highway operated by Tier 1 providers
- Examples: Tata Communications, AT&T, NTT
- Handle massive international data traffic

**4. Regional Distribution - Tier 2 & 3 ISPs**
- Tier 2/3 ISPs distribute internet to cities, towns, villages
- Examples: Airtel, Jio, ACT, BSNL

**5. Local Distribution - Last Mile**
- Fiber optic cables, coaxial, or DSL lines to neighborhoods
- Connected to homes and buildings

**6. Home Connection - Modem & Router**
- Modem converts signals to digital data
- Router creates Wi-Fi and assigns IP addresses to devices

**7. Device Access**
- Devices connect to router via Wi-Fi
- When accessing websites: Device → Router → ISP → Tier 1 → Data Center

### Mobile Internet

Mobile networks follow a similar architecture:

**Tower Function:** Acts like a powerful router with 10-15 km coverage range

**Data Route:**
- FTTH (Fiber-to-the-Home): Direct fiber to home router
- FTTT (Fiber-to-the-Tower): Fiber to tower, then radio signals (3G, 4G, 5G)

**Phone Components:**
- Special mobile antenna separate from Wi-Fi antenna
- Built-in modem converts radio waves to digital data
- SIM card determines tower selection and validates recharge status

---

## IP Addressing

### IPv4 Addresses & Subnet Masks

**IP Address Format:**
- 32-bit binary number divided into 4 octets (8 bits each)
- Example: 192.168.0.1
- Range: 0.0.0.0 to 255.255.255.255
- Total unique addresses: 4,294,967,296

**Subnet Mask:**
- 32-bit number that divides IP into Network and Host portions
- Example: 255.255.255.0 (network: first 24 bits, host: last 8 bits)
- CIDR Notation: 192.168.1.10/24 (equivalent to above)

**Reserved Ranges:**
- **127.0.0.0 - 127.255.255.255:** Loopback testing (localhost)
- **127.0.0.1:** Loopback address (internal testing)

### Dynamic vs Static IP

| Aspect | Dynamic IP | Static IP |
|--------|-----------|-----------|
| **Definition** | Changes over time | Fixed, doesn't change |
| **Assignment** | DHCP (automatic) | Manual or ISP-assigned |
| **Cost** | Free with plan | Usually extra charge |
| **Use Cases** | Home, personal devices | Servers, web hosting |
| **Configuration** | Automatic, no setup | Manual setup required |

**Recommendation:** Use Static IP for servers and remote access; Dynamic IP for general browsing.

### Private vs Public IP

**Public IP Address:**
- Internet-facing address assigned by ISP
- Globally unique, routable on internet
- Required for direct internet access
- Can be checked at whatismyipaddress.com
- Limited availability (IPv4 exhaustion issue)

**Private IP Address:**
- Local network only (LAN)
- Not accessible from public internet
- Reusable across different networks
- More secure (not exposed to internet)

**Private IP Ranges (RFC 1918):**

| Range | Addresses | Usage |
|-------|-----------|-------|
| 10.0.0.0 - 10.255.255.255 | 16,777,216 | Large organizations |
| 172.16.0.0 - 172.31.255.255 | 1,048,576 | Medium networks |
| 192.168.0.0 - 192.168.255.255 | 65,536 | Home/small business |

**NAT (Network Address Translation):**
- Traditional: Router gets public IP, internal devices get private IPs
- Modern: ISP uses CG-NAT (Carrier Grade NAT) with extra layer
- Flow: Device (private IP) → Home Router (private IP) → ISP Router (public IP) → Internet

### Port Forwarding

**Concept:** Make your local server publicly accessible via your ISP's public IP.

**Process:**
1. Get Static Public IP (or note current dynamic IP)
2. Run local server (e.g., on port 5500)
3. Configure port forwarding in router:
   - Public port (e.g., 5500) → Forward to Local IP:5500
4. Access from anywhere: http://123.45.67.89:5500

**Multiple Servers:** Run multiple servers on different ports (3000, 8080, 5500, etc.)

### IPv6 Addresses

**Format:**
- 128-bit address (vs IPv4's 32-bit)
- 8 groups of 4 hexadecimal digits
- Example: 2001:0db8:0000:0000:0000:ff00:0042:8329
- Shortened: 2001:db8::ff00:42:8329

**Address Types:**

| Type | Range | Purpose |
|------|-------|---------|
| **GUA** | Starts with 2-3 | Internet routable, globally unique |
| **Temporary GUA** | Random values | Privacy, auto-changes |
| **Link-Local** | fe80::/10 | Same LAN segment only |

**Browser Access:** Use square brackets for IPv6: `http://[2401:4900:1c60::1]:4000`

---

## Domain Names & DNS

### Domain Hierarchy

**1. Root Level Domain (RLD)**
- Represented by a dot (.)
- Managed by ICANN
- Top level of entire DNS system

**2. Top-Level Domain (TLD)**
- Examples: .com, .org, .net, .gov, .in
- Each managed by specific organizations
- Right to create Second-Level Domains

**3. Second-Level Domain (SLD)**
- Example: google in google.com
- Registered through domain registrars
- Registered ownership by users

**4. Subdomain**
- Example: www in www.google.com
- Can be nested multiple levels deep
- Example: mail.support.google.com

**Domain Naming Rules:**
- Total length ≤ 255 characters
- Each label (between dots) ≤ 63 characters

### How DNS Works

**Resolution Steps:**

1. **Browser Cache Check:** Look for cached IP
2. **OS Cache Check:** Check system DNS cache
3. **Recursive Resolver Query:** Ask ISP or public DNS (8.8.8.8, 1.1.1.1)
4. **Root Server Query:** Get TLD server address
5. **TLD Server Query:** Get Authoritative Name Server address
6. **Authoritative Server Query:** Get actual IP address
7. **Browser Connection:** Connect to IP address

**Name Servers:**
- Specialized servers storing DNS records
- Record types: A (IPv4), AAAA (IPv6), MX (mail), etc.
- Authoritative Name Server: Final source of domain IP

**TTL (Time To Live):**
- Value in seconds for how long DNS records can be cached
- Short TTL: Updates reflect quickly, more DNS queries
- Long TTL: Better performance, slower updates

### DNS Hijacking

**Definition:** Malicious redirection of domain names to wrong IP addresses.

**Types:**
- Router level hijacking
- Local DNS hijacking (/etc/hosts file modification)
- Man-in-the-Middle (MITM) attacks
- ISP-level hijacking

**Protection:**
- Change default router password
- Use secure DNS (Google: 8.8.8.8, Cloudflare: 1.1.1.1)
- Enable DNSSEC
- Keep OS and router firmware updated
- Check hosts file regularly
- Use antivirus software

---

## Protocols & Communication

### Why Protocols Were Developed

Before protocols, different networks used different rules and couldn't communicate. Protocols define a common language for all computers to follow.

**Protocol Functions:**
- Data formatting (headers, payloads)
- Addressing (IP addresses)
- Routing (data path)
- Error control (detection & correction)
- Flow control (transmission rate)
- Session management (connection lifecycle)

### TCP/IP - The Universal Protocol

**History:**
- Created in 1970s by Vint Cerf and Bob Kahn
- ARPANET switched to TCP/IP in 1983
- Entire world adopted it
- Foundation of the modern internet

**Types of Protocols by Function:**

| Category | Examples |
|----------|----------|
| Communication | TCP/IP, HTTP, WebSocket |
| Security | SSL/TLS, HTTPS, SSH |
| File Transfer | FTP, SFTP, TFTP |
| Email | SMTP, IMAP, POP3 |
| Routing | RIP, OSPF, BGP |

### HTTP - HyperText Transfer Protocol

**Definition:** Communication protocol for transferring data between browser (client) and server (website).

**What HTTP Does:**
- Defines rules for browser requests (HTTP Request)
- Defines rules for server responses (HTTP Response)
- Foundation of all web browsing

### TCP vs UDP

**TCP (Transmission Control Protocol):**
- Connection-oriented (3-way handshake)
- Reliable delivery (ordered, no loss)
- Slower but guaranteed
- Use cases: Web browsing, file transfer, email

**UDP (User Datagram Protocol):**
- Connectionless
- Fast but unreliable
- No delivery guarantee
- Use cases: Video calls, gaming, streaming

**Latest:** HTTP/3 uses QUIC (UDP-based for better performance)

---

## Network Devices

### Device Comparison Table

| Device | Layer | Function | Example |
|--------|-------|----------|---------|
| **Host** | - | End user device | Laptop, Mobile |
| **Repeater** | Physical (L1) | Boosts weak signals | Long-distance LAN |
| **Hub** | Physical (L1) | Broadcasts to all | Old LANs |
| **Switch** | Data Link (L2) | Routes to destination (MAC) | Modern LANs |
| **Bridge** | Data Link (L2) | Connects LAN segments | Old + new networks |
| **Router** | Network (L3) | Routes between networks (IP) | Home Wi-Fi |
| **Modem** | - | Digital ↔ Analog conversion | ISP modem |
| **Access Point** | Data Link (L2) | Wireless network access | Wi-Fi hotspot |

### MAC Address (Media Access Control)

**Definition:** Unique 48-bit hardware identifier assigned to every network interface.

**Format:** 00:1A:2B:3C:4D:5E (hexadecimal)

**Characteristics:**
- Permanent (hardware-based)
- One per network interface (Wi-Fi, Ethernet, Bluetooth)
- Used for Hop-to-Hop delivery within LAN
- Router uses MAC ↔ IP mapping table

**Comparison with IP:**
- **IP Address:** Logical, changeable (dynamic)
- **MAC Address:** Physical, permanent (hardware)

### Network Interfaces

**PC Internet Access Methods:**
- Wi-Fi (wireless, most common)
- Ethernet cable (direct wired, stable)
- Bluetooth tethering (mobile → PC)
- USB tethering (mobile → PC, more stable)

**Mobile Internet Access:**
- Wi-Fi
- Bluetooth
- USB
- Cellular data (SIM card - 4G/5G)

**Key Point:** Each interface gets unique IP address; OS prioritizes which to use.

---

## Network Types

### LAN - Local Area Network

**Range:** Within a building or small area

**Examples:**
- Home Wi-Fi
- Office networks
- Gaming cafés
- College labs

**Characteristics:**
- High speed
- Private network
- Easily managed

### MAN - Metropolitan Area Network

**Range:** Entire city or metropolitan area

**Examples:**
- Cable TV networks
- Broadband providers
- City-wide Wi-Fi

**Characteristics:**
- Medium range
- Public or private ownership

### WAN - Wide Area Network

**Range:** Large geographic area (cities, countries, continents)

**Examples:**
- The Internet (largest WAN)
- Bank networks across regions
- Undersea submarine cables

**Characteristics:**
- Long-distance communication
- Slower than LAN
- Expensive to maintain

### Creating Your Own Networks

**LAN Setup (Wired):**
1. Connect router to power
2. Connect devices via Ethernet cables
3. Router assigns IPs automatically (DHCP)
4. Verify with ipconfig (Windows) or ifconfig (Mac/Linux)

**LAN Setup (Wi-Fi):**
1. Power on router
2. Set SSID and password
3. Connect devices to Wi-Fi
4. Check IP is in same range (e.g., 192.168.1.x)

**WAN Setup (One-Way):**
1. Connect router WAN port to another router LAN port
2. Second router assigns IP to first router
3. First router network can access second network

**WAN Setup (Two-Way - Advanced):**
1. Connect router LAN ports together
2. Disable DHCP on one router
3. Adjust subnet settings and routing rules
4. Configure to avoid IP conflicts

---

## Networking Setup & Configuration

### Port Numbers

**Why Needed:** Allow multiple networked applications on one device.

**Port Ranges:**

| Range | Category | Description |
|-------|----------|-------------|
| 0–1023 | Well-Known | System services, requires privileges |
| 1024–49151 | Registered | Application-specific ports |
| 49152–65535 | Dynamic/Private | Temporary client ports |

**Common Ports:**

| Port | Service | Description |
|------|---------|-------------|
| 20, 21 | FTP | File transfer |
| 22 | SSH | Secure remote access |
| 25 | SMTP | Send emails |
| 53 | DNS | Domain resolution |
| 80 | HTTP | Web traffic |
| 110 | POP3 | Retrieve emails |
| 143 | IMAP | Email access |
| 443 | HTTPS | Secure web traffic |
| 3306 | MySQL | Database |
| 5432 | PostgreSQL | Database |
| 8080 | HTTP Alt | Development/proxy |

**Default Behavior:** If no port specified, browsers use port 80.

---

## Security

### Firewall

**Definition:** Network security system monitoring incoming and outgoing traffic based on rules.

**Network Profiles:**

| Profile | Characteristics | Use Case |
|---------|-----------------|----------|
| **Public** | Strictest rules, no device discovery | Coffee shop Wi-Fi |
| **Private** | Relaxed rules, device discovery allowed | Home Wi-Fi |
| **Domain** | Centrally managed, enterprise controlled | Office networks |

**Rule Types:**

- **Inbound Rules:** Control traffic entering (default: blocked for security)
- **Outbound Rules:** Control traffic leaving (default: allowed)

**Deep Packet Inspection (DPI):** Advanced firewalls inspect packet content, not just headers.

---

## OSI Model & Topology

### OSI Model - 7 Layers

**Layer 7 - Application:** End-user applications (HTTP, HTTPS, FTP, SMTP, email clients, browsers)

**Layer 6 - Presentation:** Data transformation (serialization, compression, encryption/decryption)

**Layer 5 - Session:** Connection management (establish, maintain, terminate sessions)

**Layer 4 - Transport:** Segments & ports (TCP/UDP, service-to-service delivery)

**Layer 3 - Network:** IP addressing (routers, end-to-end delivery)

**Layer 2 - Data Link:** MAC addressing & frames (switches, hop-to-hop delivery)

**Layer 1 - Physical:** Raw signals (cables, electromagnetic waves)

**Encapsulation:** Data flows Application → Physical, each layer adds information

**Decapsulation:** Data flows Physical → Application, each layer removes its information

### Network Topologies

| Topology | Structure | Pros | Cons |
|----------|-----------|------|------|
| **Point-to-Point** | 2 devices, direct link | Simple, fast | Limited |
| **Bus** | Single central cable | Cheap | Cable failure = network down |
| **Ring** | Circular path | All devices equal | Link failure affects ring |
| **Star** | Central hub | Node failure isolated | Hub failure = full outage |
| **Mesh** | Every device connected | Highly reliable | Expensive, complex |
| **Tree** | Hierarchical structure | Scalable, flexible | More complex |
| **Hybrid** | Multiple topology mix | Flexible | Complex management |

---

## Remote Access & File Transfer

### SSH - Secure Shell

**Definition:** Protocol for secure remote terminal access and command execution.

**Default Port:** 22

**Installation:**
```bash
sudo apt update
sudo apt install openssh-server
sudo ufw allow ssh
sudo systemctl status ssh
```

**Check Network Details:**
```bash
hostname -I          # Get IP address
whoami              # Get username
```

**Connect to Remote System:**
```bash
ssh username@ip_address
# Example: ssh aviral@192.168.1.9
```

### SCP - Secure Copy Protocol

**Definition:** Command-line tool using SSH to securely transfer files.

**Syntax:**
```bash
scp [options] [source] [destination]
```

**Local → Remote (Send File):**
```bash
scp myfile.txt aviral@192.168.1.9:/home/aviral/Documents/
```

**Remote → Local (Receive File):**
```bash
scp aviral@192.168.1.9:/home/aviral/report.pdf ./Downloads/
```

**Folder Transfer (Recursive):**
```bash
scp -r ./myProject aviral@192.168.1.9:/home/aviral/
```

**Key Point:** SCP uses SSH automatically - no separate server needed.

### SSH Key Pairs

**Concept:** Public-private key authentication for password-less, secure login.

**How It Works:**
- Public key stored on server (acts as lock)
- Private key kept on local computer (acts as key)
- Authentication via cryptographic challenge-response

**Generate Keys:**
```bash
ssh-keygen
# Creates: id_rsa (private), id_rsa.pub (public)
```

**Copy Public Key to Server:**
```bash
ssh-copy-id user@server
# Adds your public key to ~/.ssh/authorized_keys on server
```

**Authentication Process:**
1. Server creates challenge using public key
2. Client decrypts using private key
3. If successful → access granted

**Benefits:**
- No password typing needed
- Immune to bruteforce attacks
- Enhanced security
- Private key never leaves your system

---

## Summary

Networking is the foundation of modern computing. Understanding these concepts helps you:
- Design efficient client-server architectures
- Troubleshoot connectivity issues
- Implement proper security measures
- Scale applications globally
- Deploy on cloud platforms

Start with fundamentals (LANs, IP addressing, DNS) and build toward advanced topics (WANs, security protocols, remote access).
