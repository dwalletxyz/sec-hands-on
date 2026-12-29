# Kali Linux Hands-On Lab — Complete Guide

A fully structured, logical, and practical guide to Kali Linux tools organized by penetration testing phase. Every module includes:

- **OSI Model mapping** (all 7 layers explained per tool)
- **Full command usage** with real-world options
- **Weakness and security analysis** per tool
- **Hands-on lab scenario** (mostly targeting Metasploitable2)
- **Defense/mitigation table** at the end of each module

---

## Prerequisites

| Requirement | Details |
|-------------|---------|
| Kali Linux | 2023.x or newer |
| Lab target | Metasploitable2 (192.168.56.102 by convention) |
| Network | Host-only or NAT network in VirtualBox/VMware |
| Legal | Only attack systems you own or have explicit written permission to test |

---

## The 16 Modules — Complete Logical Order

| # | Folder | Focus | Key Tools |
|---|--------|-------|-----------|
| 01 | `01-reconnaissance` | Passive + active OSINT | theHarvester, Maltego, Recon-ng, WHOIS, DNSRecon, Shodan, Amass |
| 02 | `02-scanning-and-enumeration` | Host/port/service discovery | Nmap, Masscan, Netdiscover, Enum4linux, Nbtscan, Nikto, Gobuster |
| 03 | `03-vulnerability-analysis` | CVE identification | OpenVAS, Nessus, NSE vuln scripts, Searchsploit, Lynis, Vulners |
| 04 | `04-web-application-attacks` | OWASP Top 10 | Burp Suite, SQLMap, OWASP ZAP, XSStrike, Commix, Wfuzz, LFI manual |
| 05 | `05-database-attacks` | Direct DB exploitation | SQLMap direct, MySQL client, Hydra DB, Metasploit DB modules, MongoDB, Redis |
| 06 | `06-password-attacks` | Online + offline cracking | Hydra, Medusa, John the Ripper, Hashcat, Pass-the-Hash, CeWL |
| 07 | `07-wireless-attacks` | Wi-Fi + Bluetooth | aircrack-ng, hcxtools, Reaver, Evil Twin, Kismet, Bluetooth tools |
| 08 | `08-exploitation-frameworks` | Known CVE exploitation | Metasploit, msfvenom, Meterpreter, BeEF |
| 09 | `09-post-exploitation` | Priv-esc + persistence + pivoting | LinPEAS/WinPEAS, Mimikatz, Impacket, evil-winrm, SSH tunneling |
| 10 | `10-social-engineering` | Human vector attacks | SET, GoPhish, Evilginx2, Maltego social, USB drops, Vishing |
| 11 | `11-sniffing-and-spoofing` | MitM, ARP, DNS, LLMNR | Wireshark, tcpdump, Arpspoof, Ettercap, Bettercap, sslstrip, Responder |
| 12 | `12-denial-of-service` | Availability attacks | hping3, Slowloris, LOIC, Metasploit DoS, macof, Yersinia STP |
| 13 | `13-forensics-and-reverse-engineering` | Investigation + malware analysis | Autopsy, Volatility, Binwalk, Foremost, Ghidra, radare2, Cuckoo |
| 14 | `14-reporting-and-documentation` | Findings communication | Dradis, Faraday, CherryTree, Metasploit export, report template |
| 15 | `15-anonymity-and-evasion` | Detection bypass | Tor/Proxychains, macchanger, Nmap evasion, Veil, DNS tunneling |
| 16 | `16-services-and-other-tools` | Protocol-specific attacks | nc, socat, OpenSSL, Impacket, SSH/FTP/SMTP/DNS/LDAP/RDP/VNC testing |

---

## OSI Model — Quick Reference

```
Layer 7 — Application    HTTP, FTP, SSH, DNS, SMTP, SNMP, RDP
Layer 6 — Presentation   TLS/SSL, encoding, compression, encryption
Layer 5 — Session        NetBIOS, RPC, Meterpreter sessions, Kerberos
Layer 4 — Transport      TCP, UDP — ports, SYN/ACK, flow control
Layer 3 — Network        IP, ICMP, routing, ARP at L3 boundary
Layer 2 — Data Link      Ethernet frames, MAC addresses, ARP, 802.1Q
Layer 1 — Physical       Cables, radio (Wi-Fi), bits on the wire
```

**Rule of thumb:** Most attacks land at L7. Most defenses start at L4 (firewall) and L7 (WAF, AV, EDR). The most dangerous overlooked layers are L2 (ARP, VLAN) and L6 (TLS/crypto).

---

## Lab Setup (Quick Reference)

```bash
# Metasploitable2 — intentionally vulnerable Linux target
# Download: https://sourceforge.net/projects/metasploitable/

# DVWA — web application target (runs on Metasploitable2 at /dvwa)
# testphp.vulnweb.com — legal online practice target (Acunetix)

# Start PostgreSQL + Metasploit DB
sudo systemctl start postgresql
sudo msfdb init
msfconsole

# Verify network connectivity
ping 192.168.56.102
sudo nmap -sn 192.168.56.0/24

# Set up Apache to serve files to targets
sudo systemctl start apache2
# Drop payloads/scripts in /var/www/html/
```

---

## Penetration Testing Methodology

```
Phase 1  →  Reconnaissance     (Module 01)
Phase 2  →  Scanning            (Module 02)
Phase 3  →  Vulnerability Analysis (Module 03)
Phase 4  →  Exploitation
              ├── Web Apps       (Module 04)
              ├── Databases      (Module 05)
              ├── Passwords      (Module 06)
              ├── Wireless       (Module 07)
              └── Frameworks     (Module 08)
Phase 5  →  Post-Exploitation  (Module 09)
Phase 6  →  Reporting          (Module 14)
Supporting  →  Social Eng.     (Module 10)
            →  Sniffing/Spoof  (Module 11)
            →  DoS             (Module 12)
            →  Forensics       (Module 13)
            →  Evasion         (Module 15)
            →  Services        (Module 16)
```

---

## Legal Disclaimer

All techniques in this guide are for **authorized security testing and education only**.  
Attacking systems without written permission is illegal under:
- Computer Fraud and Abuse Act (CFAA) — USA
- Computer Misuse Act — UK
- Equivalent laws in all jurisdictions

Always test in an isolated lab (VirtualBox/VMware) or against systems where you have explicit written authorization.
