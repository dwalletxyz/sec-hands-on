# 02 — Scanning and Enumeration

Scanning moves from passive intelligence to active probing. You send packets and analyze responses to map open ports, running services, OS types, and service versions. Enumeration extracts detailed information from discovered services.

---

## OSI Layer Context

| Layer | Relevance |
|-------|-----------|
| **L7 Application** | Banner grabbing, service-specific enumeration (HTTP, FTP, SMB) |
| **L6 Presentation** | SSL/TLS cipher enumeration, certificate details |
| **L5 Session** | NetBIOS session enumeration, RPC endpoint mapping |
| **L4 Transport** | TCP/UDP port scanning, SYN/ACK/FIN probes |
| **L3 Network** | ICMP ping sweeps, TTL-based OS fingerprinting |
| **L2 Data Link** | ARP scanning for live hosts on local segment |
| **L1 Physical** | Network topology inference from TTL/latency |

---

## Logical Order

```
1. Host discovery (what is alive?)
   a. ARP scan (local LAN)
   b. ICMP sweep (routed networks)
2. Port scanning (what ports are open?)
   a. TCP SYN scan (fast, stealthy)
   b. UDP scan (slower, finds DNS/SNMP/TFTP)
3. Service/version detection (what is running?)
4. OS fingerprinting
5. Service-specific enumeration
   a. SMB (Windows shares, users)
   b. SNMP (device config, community strings)
   c. LDAP (Active Directory objects)
   d. NFS / RPC
6. Correlate and build a target profile
```

---

## Tools

### Nmap — The Core Scanner

```bash
# Host discovery only (no port scan)
nmap -sn 192.168.1.0/24

# ARP scan on local LAN (fastest, most reliable)
nmap -PR -sn 192.168.1.0/24

# TCP SYN scan (requires root) — fast, half-open
sudo nmap -sS 192.168.1.10

# Full TCP connect scan (no root needed)
nmap -sT 192.168.1.10

# UDP scan (slow — be patient)
sudo nmap -sU --top-ports 100 192.168.1.10

# Service version detection
sudo nmap -sV 192.168.1.10

# OS fingerprinting
sudo nmap -O 192.168.1.10

# Aggressive scan: OS + version + scripts + traceroute
sudo nmap -A 192.168.1.10

# Scan all 65535 ports
sudo nmap -p- 192.168.1.10

# Specific port range
sudo nmap -p 80,443,8080,8443,22,21,25,110,143,3306,3389 192.168.1.10

# Save output (all formats)
sudo nmap -sV -O -oA /tmp/scan_results 192.168.1.10

# Stealth / timing (T0=paranoid, T5=insane)
sudo nmap -sS -T2 192.168.1.10

# Script scan — run default NSE scripts
sudo nmap -sC 192.168.1.10

# Specific NSE script
sudo nmap --script=http-headers 192.168.1.10
sudo nmap --script=smb-os-discovery 192.168.1.10
sudo nmap --script=vuln 192.168.1.10
```

**OSI Layer:** L2 (ARP), L3 (ICMP/IP), L4 (TCP/UDP), L7 (scripts)  
**Weakness exposed:** Open ports, service versions, OS, misconfigurations  
**Defense:** Firewall unnecessary ports; use IDS/IPS; patch services

---

### Masscan — Blazing-Fast Port Scanner

```bash
# Scan entire /24 for port 80
sudo masscan 192.168.1.0/24 -p80

# Multiple ports, rate limited to 1000 pps (be careful with rate)
sudo masscan 192.168.1.0/24 -p22,80,443,3389 --rate=1000

# Save results
sudo masscan 192.168.1.0/24 -p1-65535 --rate=5000 -oL /tmp/masscan_out.txt

# Feed masscan results into nmap for version scan
masscan -p1-65535 192.168.1.10 --rate=5000 -oG /tmp/open_ports.gnmap
# Then: grep "open" /tmp/open_ports.gnmap | awk '{print $2}' | xargs nmap -sV -p-
```

**OSI Layer:** L3, L4  
**Weakness exposed:** Any open port at internet scale  
**Defense:** Egress filtering; rate limiting on firewalls

---

### Netdiscover — ARP-Based Host Discovery

```bash
# Passive mode (just listen for ARP traffic)
sudo netdiscover -p

# Active scan on a range
sudo netdiscover -r 192.168.1.0/24

# Specific interface
sudo netdiscover -i eth0 -r 10.0.0.0/8
```

**OSI Layer:** L2  
**Weakness exposed:** All live hosts on the local segment  
**Defense:** Dynamic ARP Inspection (DAI) on managed switches

---

### Enum4linux — SMB / NetBIOS Enumeration

```bash
# Full enumeration
enum4linux -a 192.168.1.10

# Enumerate users only
enum4linux -U 192.168.1.10

# Enumerate shares
enum4linux -S 192.168.1.10

# Enumerate groups
enum4linux -G 192.168.1.10

# Enumerate password policy
enum4linux -P 192.168.1.10

# Null session (no credentials)
enum4linux -n 192.168.1.10
```

**OSI Layer:** L7 (SMB/CIFS over L4 TCP 445)  
**Weakness exposed:** Null session access, user/group lists, share names  
**Defense:** Disable null sessions (`RestrictAnonymous=2`); disable SMBv1; require auth

---

### Nbtscan — NetBIOS Name Table Scanner

```bash
sudo nbtscan 192.168.1.0/24
sudo nbtscan -v -s : 192.168.1.10
```

**OSI Layer:** L7 (NetBIOS over L4 UDP 137)  
**Weakness exposed:** Hostname, domain, MAC address, running services  
**Defense:** Disable NetBIOS over TCP/IP if not needed

---

### SNMP Enumeration

```bash
# Check if SNMP is open
sudo nmap -sU -p 161 --script=snmp-info 192.168.1.10

# snmpwalk — walk the full MIB tree
snmpwalk -v2c -c public 192.168.1.10

# Common community strings brute-force
onesixtyone -c /usr/share/doc/onesixtyone/dict.txt 192.168.1.10

# snmpenum — enumerate users, processes, interfaces
snmpwalk -v1 -c public 192.168.1.10 1.3.6.1.4.1.77.1.2.25  # user accounts (Windows)
snmpwalk -v1 -c public 192.168.1.10 1.3.6.1.2.1.25.4.2.1.2  # running processes
snmpwalk -v1 -c public 192.168.1.10 1.3.6.1.2.1.6.13.1.3    # TCP connections
```

**OSI Layer:** L7 (UDP 161)  
**Weakness exposed:** Device config, users, processes, interfaces, routing table  
**Defense:** Use SNMPv3 with authentication+encryption; never use "public"/"private"

---

### Nikto — Web Server Scanner

```bash
# Basic scan
nikto -h http://192.168.1.10

# Specify port
nikto -h 192.168.1.10 -p 8080

# HTTPS
nikto -h https://192.168.1.10 -ssl

# Save report
nikto -h http://192.168.1.10 -o /tmp/nikto_report.html -Format html

# Tune: 1=interesting files, 2=misconfig, 3=info disclosure, 4=injection, 9=SQL
nikto -h http://192.168.1.10 -Tuning 1234
```

**OSI Layer:** L7  
**Weakness exposed:** Outdated software, dangerous files, misconfigurations, default files  
**Defense:** Update web server; remove default/test pages; WAF rules

---

### Gobuster / Dirb — Directory Brute-Force

```bash
# Gobuster directory scan
gobuster dir -u http://192.168.1.10 -w /usr/share/wordlists/dirb/common.txt

# With extensions
gobuster dir -u http://192.168.1.10 -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -x php,html,txt,bak

# DNS subdomain brute-force
gobuster dns -d example.com -w /usr/share/wordlists/amass/subdomains.lst

# Dirb (classic)
dirb http://192.168.1.10 /usr/share/wordlists/dirb/big.txt
```

**OSI Layer:** L7  
**Weakness exposed:** Hidden admin panels, backup files, config files  
**Defense:** Return 403/404 for unlisted paths; monitor for brute-force in logs

---

## Hands-On Lab Scenario

**Target:** Metasploitable2 at 192.168.56.102 (local lab VM)

```bash
# Step 1 — Discover host
sudo nmap -sn 192.168.56.0/24

# Step 2 — Full port scan with version + scripts
sudo nmap -sS -sV -sC -O -p- -T4 192.168.56.102 -oA /tmp/meta2_scan

# Step 3 — SMB enumeration
enum4linux -a 192.168.56.102

# Step 4 — SNMP enumeration
onesixtyone -c /usr/share/doc/onesixtyone/dict.txt 192.168.56.102
snmpwalk -v1 -c public 192.168.56.102

# Step 5 — Web server
nikto -h http://192.168.56.102
gobuster dir -u http://192.168.56.102 -w /usr/share/wordlists/dirb/common.txt

# Step 6 — Build service map: port → service → version → known CVEs
```

---

## Security Weaknesses Summary

| Weakness | Impact | Mitigation |
|----------|--------|-----------|
| Open ports with no firewall | Direct attack surface | Host-based firewall; network segmentation |
| SMB null sessions | User/share enumeration without credentials | `RestrictAnonymous=2`; disable SMBv1 |
| SNMPv1/v2 with default community strings | Full device disclosure | SNMPv3; rename community strings |
| Directory listing enabled | Source/config file exposure | `Options -Indexes` in Apache/Nginx |
| Verbose banners | Version fingerprinting | Suppress or fake service banners |
| UDP ports unmonitored | SNMP/DNS/TFTP abuse | Scan UDP regularly; firewall UDP |
