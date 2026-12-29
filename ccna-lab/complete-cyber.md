# Complete Cybersecurity Reference — Network Security from L1 to L7

> **This document covers everything** from physical port security up through application-layer attacks,
> mapped to the OSI model at every step so you always know *where* in the stack a threat lives
> and *which* Cisco CLI command stops it.
>
> **Prerequisite files:** `cli-noted.md` → `day4-cli.md` → `advance-cisco.md` → this file.

---

## Table of Contents

| Section | Topic |
|---|---|
| **Part 1** | OSI Security Model — Threats & Defenses Layer by Layer |
| **Part 2** | Switch Security Deep Dive |
| **Part 3** | Router & Firewall Security Deep Dive |
| **Part 4** | Attack Types — Full Catalog |
| **Part 5** | Cisco ASA Security Hardening |
| **Part 6** | Cryptography Fundamentals on Cisco |
| **Part 7** | PKI, Certificates & CA on IOS |
| **Part 8** | VPN Deep Dive (IPsec, SSL, DMVPN) |
| **Part 9** | Identity — AAA, 802.1X, RADIUS, TACACS+ |
| **Part 10** | Intrusion Detection & Prevention (IDS/IPS) |
| **Part 11** | Security Monitoring — Logging, SNMP, NetFlow, Syslog |
| **Part 12** | Incident Response & Forensics CLI |
| **Part 13** | Hardening Checklist — Switch, Router, ASA |
| **Part 14** | Full OSI Threat & Defense Matrix |

---

---

# PART 1 — OSI Security Model: Threats & Defenses Layer by Layer

> Read this section first. Every attack in the catalog (Part 4) maps back to one of these layers.
> Every Cisco CLI command you will ever use for security sits at one of these seven layers.

---

## Layer 1 — Physical Security
**Threat surface:** Anyone with physical access owns the device — they can console in, boot to ROMMON, and reset passwords.
**PDU:** Bit.

### Attacks at L1
| Attack | Description |
|---|---|
| **Physical console access** | Attacker plugs into console port, bypasses all auth |
| **Port tapping / wiretap** | Passive copper tap on a cable reads all traffic |
| **Optical splitter tap** | Passive fibre tap — undetectable, no signal loss |
| **Rogue device insertion** | Plug in a hub/switch/AP to extend access |
| **Power disruption (DoS)** | Cut power or trigger UPS failure |
| **Cable disconnection** | Pull a trunk cable to cause STP reconvergence or failover |
| **Dumpster diving** | Discard hardware contains config in NVRAM/flash |

### Cisco CLI Defenses — L1

```
# Lock the console port with a password + short timeout
Router(config)# line console 0
Router(config-line)# password console_pass
Router(config-line)# login local                      ! use username database, not just a password
Router(config-line)# exec-timeout 3 0                 ! 3 min idle = disconnect (reduces unattended window)
Router(config-line)# exit

# Disable unused physical ports (attackers cannot plug in)
SW1(config)# interface range fastethernet 0/5 - 24
SW1(config-if-range)# shutdown                        ! every unused port should be administratively down
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 999      ! put unused ports in a dead VLAN (not VLAN 1)
SW1(config-if-range)# exit

# Dead VLAN — no routing, no SVI, no IP address (isolates anything plugged into unused ports)
SW1(config)# vlan 999
SW1(config-vlan)# name UNUSED_DEAD_VLAN
SW1(config-vlan)# exit

# ROMMON password recovery prevention (disables break key on console — IOS 15+)
Router(config)# no service password-recovery         ! WARNING: if you forget the password, you lose the device

# Verify
SW1# show interfaces status | include disabled        ! confirm unused ports are shutdown
```

---

## Layer 2 — Data Link Security
**Threat surface:** Switches operate at L2 — an attacker on the same LAN can manipulate the MAC table, VLAN tags, STP topology, and ARP cache.
**PDU:** Frame.

### Attacks at L2
| Attack | Description |
|---|---|
| **MAC flooding** | Flood switch with fake MACs → fill CAM table → switch becomes a hub → attacker sees all traffic |
| **MAC spoofing** | Change NIC MAC to impersonate another device |
| **VLAN hopping (switch spoofing)** | Configure attacker NIC to act as a trunk → access all VLANs |
| **VLAN hopping (double-tagging)** | Nest two 802.1Q tags → first tag stripped by switch → inner tag carries frame to victim VLAN |
| **STP attack** | Send BPDUs with priority 0 → become root bridge → all traffic flows through attacker |
| **ARP spoofing / ARP poisoning** | Send gratuitous ARPs mapping attacker MAC to victim IP → MITM |
| **DHCP starvation** | Exhaust DHCP pool with fake Discovers → legitimate hosts get no IP |
| **DHCP spoofing** | Run rogue DHCP server → give hosts attacker as default gateway → MITM |
| **CDP/LLDP reconnaissance** | Read CDP frames → learn device type, IOS version, IP — zero effort |

### Cisco CLI Defenses — L2

```
# ==================== PORT SECURITY (stops MAC flooding + spoofing) ====================
SW1(config)# interface fastethernet 0/1
SW1(config-if)# switchport mode access
SW1(config-if)# switchport port-security                        ! enable port security
SW1(config-if)# switchport port-security maximum 2             ! max 2 MACs on this port
SW1(config-if)# switchport port-security mac-address sticky    ! learn & lock the first MACs seen
SW1(config-if)# switchport port-security violation shutdown    ! shutdown on violation (most secure)
#                                              restrict = drop + log (port stays up)
#                                              protect  = drop silently (least secure)
SW1(config-if)# exit

# Recover an err-disabled port after a violation
SW1(config)# errdisable recovery cause psecure-violation
SW1(config)# errdisable recovery interval 300                  ! auto-recover after 300 seconds

# ==================== DHCP SNOOPING (stops DHCP starvation + rogue DHCP) ====================
SW1(config)# ip dhcp snooping                                  ! enable globally
SW1(config)# ip dhcp snooping vlan 10,20,30                    ! apply to these VLANs

# Trust only the uplink toward the real DHCP server
SW1(config)# interface gigabitethernet 0/1                     ! uplink to router/DHCP server
SW1(config-if)# ip dhcp snooping trust                         ! DHCP offers allowed from here
SW1(config-if)# exit

# All access ports are untrusted by default — DHCP Offers arriving here are dropped
# Rate-limit DHCP requests from untrusted ports (stop starvation flood)
SW1(config)# interface fastethernet 0/1
SW1(config-if)# ip dhcp snooping limit rate 15                 ! max 15 DHCP packets/sec per port
SW1(config-if)# exit

SW1# show ip dhcp snooping binding                             ! trusted MAC→IP→port→VLAN table
SW1# show ip dhcp snooping statistics                          ! dropped packets per port

# ==================== DYNAMIC ARP INSPECTION (stops ARP spoofing/poisoning) ====================
# DAI uses the DHCP snooping binding table to validate ARP replies
SW1(config)# ip arp inspection vlan 10,20,30                   ! enable DAI on these VLANs

# Trust uplink ports (same as DHCP snooping trust)
SW1(config)# interface gigabitethernet 0/1
SW1(config-if)# ip arp inspection trust
SW1(config-if)# exit

# Rate-limit ARP requests (stop ARP flood used to overflow DAI)
SW1(config)# interface fastethernet 0/1
SW1(config-if)# ip arp inspection limit rate 100 burst interval 1   ! max 100 ARP/sec
SW1(config-if)# exit

SW1# show ip arp inspection                                    ! DAI statistics and trust map
SW1# show ip arp inspection vlan 10                            ! forwarded/dropped ARP per VLAN
SW1# show ip arp inspection statistics                         ! per-interface drop counters

# ==================== STP HARDENING (stops STP attacks) ====================
# BPDU Guard — shut port if a BPDU arrives (attacker trying to become root)
SW1(config)# spanning-tree portfast bpduguard default          ! enable on ALL PortFast ports
SW1(config)# interface fastethernet 0/1
SW1(config-if)# spanning-tree bpduguard enable                 ! explicit per-port
SW1(config-if)# exit

# Root Guard — refuse to accept a superior BPDU (preserve root bridge placement)
SW1(config)# interface gigabitethernet 0/2                     ! toward access layer switches
SW1(config-if)# spanning-tree guard root
SW1(config-if)# exit

# Loop Guard — block a port that stops receiving BPDUs (unidirectional link failure)
SW1(config)# spanning-tree loopguard default                   ! enable globally

# ==================== VLAN HOPPING PREVENTION ====================
# Explicitly set all ports — never leave them in DTP auto/desirable (auto-trunk)
SW1(config)# interface fastethernet 0/1
SW1(config-if)# switchport mode access                         ! hard-code as access — no DTP
SW1(config-if)# switchport nonegotiate                         ! disable DTP entirely
SW1(config-if)# exit

# Change native VLAN on trunks (double-tagging attack uses native VLAN 1)
SW1(config)# interface gigabitethernet 0/1
SW1(config-if)# switchport trunk native vlan 999               ! native VLAN = dead VLAN (no hosts)
SW1(config-if)# switchport trunk allowed vlan 10,20,30         ! explicit allowed list (not 'all')
SW1(config-if)# exit

# Disable VLAN 1 from trunks (default VLAN — most targeted)
SW1(config)# interface gigabitethernet 0/1
SW1(config-if)# switchport trunk allowed vlan remove 1
SW1(config-if)# exit

# ==================== CDP/LLDP HARDENING ====================
SW1(config)# no cdp run                                        ! disable CDP globally
# Or disable only on external-facing ports:
SW1(config)# interface gigabitethernet 0/1
SW1(config-if)# no cdp enable
SW1(config-if)# exit

# Verify
SW1# show port-security                                        ! all secured ports, violation counts
SW1# show ip dhcp snooping binding                             ! trusted MAC-IP table
SW1# show ip arp inspection statistics                         ! ARP drop counts
SW1# show spanning-tree inconsistentports                      ! STP guard-blocked ports
```

---

## Layer 3 — Network Security
**Threat surface:** Routers forward packets based on destination IP. Attackers can inject false routes, spoof source IPs, run reconnaissance with ICMP, or exploit routing protocol weaknesses.
**PDU:** Packet.

### Attacks at L3
| Attack | Description |
|---|---|
| **IP spoofing** | Forge source IP to impersonate another host or bypass ACLs |
| **ICMP redirect attack** | Send ICMP Redirects to reroute victim traffic through attacker |
| **Route injection (BGP/OSPF)** | Inject a fake route → steal traffic (BGP hijacking) |
| **Smurf attack** | Ping broadcast address with spoofed source → amplification DoS |
| **Teardrop / fragmentation** | Send malformed fragments → crash vulnerable IP stacks |
| **Reconnaissance (ping sweep, traceroute)** | Map the network before attacking |
| **Black hole routing** | Null-route a victim's prefix to discard their traffic |

### Cisco CLI Defenses — L3

```
# ==================== uRPF — Unicast Reverse Path Forwarding (stops IP spoofing) ====================
# uRPF checks: does a route exist for the source IP via the interface it arrived on?
# If not → the packet is spoofed → drop it.
R1(config)# interface gigabitethernet 0/1               ! WAN-facing interface
R1(config-if)# ip verify unicast source reachable-via rx ! strict mode: source must match RIB
R1(config-if)# exit

# Loose mode (for asymmetric routing — source just needs to be in routing table)
R1(config)# interface gigabitethernet 0/0
R1(config-if)# ip verify unicast source reachable-via any
R1(config-if)# exit

# ==================== OSPF Authentication (stops route injection) ====================
R1(config)# interface gigabitethernet 0/1
R1(config-if)# ip ospf authentication message-digest     ! require MD5 auth on OSPF hellos
R1(config-if)# ip ospf message-digest-key 1 md5 ospf_key123
R1(config-if)# exit

# Area-wide authentication
R1(config)# router ospf 1
R1(config-router)# area 0 authentication message-digest
R1(config-router)# exit

# ==================== EIGRP Authentication ====================
R1(config)# key chain EIGRP_KEYS
R1(config-keychain)# key 1
R1(config-keychain-key)# key-string eigrp_secret
R1(config-keychain-key)# exit
R1(config-keychain)# exit

R1(config)# interface gigabitethernet 0/1
R1(config-if)# ip authentication mode eigrp 100 md5
R1(config-if)# ip authentication key-chain eigrp 100 EIGRP_KEYS
R1(config-if)# exit

# ==================== BGP Authentication (stops BGP hijacking) ====================
R1(config)# router bgp 65001
R1(config-router)# neighbor 203.0.113.2 password bgp_secret   ! MD5 TCP session auth (RFC 2385)
R1(config-router)# exit

# BGP prefix filtering (only accept expected prefixes from peers)
R1(config)# ip prefix-list ISP_PREFIXES seq 10 permit 0.0.0.0/0    ! only accept default route from ISP
R1(config)# ip prefix-list ISP_PREFIXES seq 20 deny 0.0.0.0/0 le 32
R1(config)# router bgp 65001
R1(config-router)# neighbor 203.0.113.2 prefix-list ISP_PREFIXES in
R1(config-router)# exit

# ==================== Disable dangerous ICMP messages ====================
R1(config)# no ip redirects                             ! stop sending ICMP redirects
R1(config)# no ip proxy-arp                            ! disable proxy ARP on routed interfaces
R1(config)# interface gigabitethernet 0/1
R1(config-if)# no ip redirects
R1(config-if)# no ip unreachables                      ! stop ICMP unreachables (reduces recon info)
R1(config-if)# no ip proxy-arp
R1(config-if)# exit

# ==================== Null routing (black-hole known attackers) ====================
R1(config)# ip route 192.0.2.0 255.255.255.0 null0     ! discard traffic to/from this block
# (combine with ACL logging to detect and null-route active attack sources)

# Verify
R1# show ip verify statistics                           ! uRPF drop counts
R1# show ip ospf neighbor                               ! if auth fails, no adjacency forms
R1# show bgp neighbors 203.0.113.2 | include BGP state  ! BGP session should be Established
```

---

## Layer 4 — Transport Security
**Threat surface:** TCP and UDP sessions can be hijacked, flooded, or exploited. Port scanning reveals open services.
**PDU:** Segment / Datagram.

### Attacks at L4
| Attack | Description |
|---|---|
| **SYN flood** | Send millions of TCP SYNs → exhaust server connection table (half-open connections) |
| **TCP session hijack** | Predict TCP sequence numbers → inject data into an existing session |
| **UDP flood** | Saturate bandwidth with UDP packets to random ports |
| **Port scanning (Nmap)** | Find open TCP/UDP ports → enumerate services |
| **Fragmented packet attack** | Overlap fragments to confuse reassembly and evade IDS |
| **ACK flood** | Flood with TCP ACKs → bypass SYN-based rate limits |

### Cisco CLI Defenses — L4

```
# ==================== Extended ACLs (filter by port) ====================
R1(config)# ip access-list extended PROTECT_SERVERS
R1(config-ext-nacl)# permit tcp any host 10.10.10.100 eq 443    ! only HTTPS to web server
R1(config-ext-nacl)# permit tcp any host 10.10.10.100 eq 80
R1(config-ext-nacl)# deny   tcp any host 10.10.10.100           ! block all other TCP to server
R1(config-ext-nacl)# permit ip any any
R1(config-ext-nacl)# exit

# ==================== TCP SYN Flood Protection (IOS TCP Intercept) ====================
# TCP Intercept sits between client and server: it completes the TCP handshake on behalf of
# the server, only forwarding to the real server after a full handshake succeeds.
R1(config)# access-list 101 permit tcp any host 10.10.10.100 eq 80

# Watch mode: monitor SYNs, alert if threshold exceeded
R1(config)# ip tcp intercept list 101
R1(config)# ip tcp intercept mode watch
R1(config)# ip tcp intercept watch-timeout 30                   ! incomplete connection timeout
R1(config)# ip tcp intercept max-incomplete high 1100           ! start aggressively dropping above 1100
R1(config)# ip tcp intercept max-incomplete low 900

# Intercept mode: proxy every connection (more protection, more CPU)
R1(config)# ip tcp intercept mode intercept

# ==================== ASA TCP/UDP Connection Limits ====================
# (On ASA — limits half-open and full connections per server)
FW1(config)# class-map CM_WEB_SERVER
FW1(config-cmap)# match access-list WEB_SERVER_ACL
FW1(config-cmap)# exit
FW1(config)# policy-map PM_PROTECT
FW1(config-pmap)# class CM_WEB_SERVER
FW1(config-pmap-c)# set connection embryonic-conn-max 500       ! max half-open (SYN flood limit)
FW1(config-pmap-c)# set connection conn-max 2000                ! max full connections
FW1(config-pmap-c)# set connection per-client-embryonic-max 10  ! per source IP SYN limit
FW1(config-pmap-c)# set connection per-client-max 50            ! per source IP full connections
FW1(config-pmap-c)# set connection timeout half-closed 0:0:30   ! half-closed TCP cleanup timer
FW1(config-pmap-c)# exit
FW1(config-pmap)# exit
FW1(config)# service-policy PM_PROTECT global

# Verify
R1# show tcp intercept statistics                               ! intercept mode: SYN counts, drops
R1# show tcp intercept connections                              ! current intercepted sessions
FW1# show conn count                                            ! current connection count vs limits
FW1# show service-policy                                        ! MPF policy hit counts
```

---

## Layer 5 — Session Security
**Threat surface:** Management sessions (console, SSH, Telnet) are the primary target. An attacker who gets a privileged session owns the device.
**PDU:** Data (session management).

### Attacks at L5
| Attack | Description |
|---|---|
| **Telnet credential sniffing** | Telnet sends username + password in cleartext → trivially captured |
| **SSH brute force** | Try thousands of passwords against the VTY SSH service |
| **Session hijacking** | Steal an authenticated session token (more common on web apps) |
| **Console piggybacking** | Attacker finds an unlocked console session left open |
| **VTY exhaustion** | Open all VTY lines (vty 0–4) and hold them → legitimate admin locked out |

### Cisco CLI Defenses — L5

```
# ==================== Enforce SSH, block Telnet ====================
Router(config)# line vty 0 4
Router(config-line)# transport input ssh                ! NEVER 'transport input all' or 'telnet'
Router(config-line)# login local                        ! local user database (not just line password)
Router(config-line)# exec-timeout 5 0                  ! 5 min idle = force disconnect
Router(config-line)# exit

# ==================== SSH hardening ====================
Router(config)# ip ssh version 2                        ! v1 is broken — never use it
Router(config)# ip ssh time-out 30                      ! auth must complete in 30s
Router(config)# ip ssh authentication-retries 2         ! 2 wrong passwords → disconnect
Router(config)# ip ssh source-interface loopback0       ! SSH listens only on loopback IP

# ==================== Restrict VTY by source IP (ACL) ====================
# Only the management subnet can SSH to this device
Router(config)# access-list 50 permit 10.10.10.0 0.0.0.255   ! management hosts only
Router(config)# access-list 50 deny any log                   ! log everything else
Router(config)# line vty 0 4
Router(config-line)# access-class 50 in                       ! apply ACL to VTY lines
Router(config-line)# exit

# ==================== Privilege levels ====================
# Restrict what different users can do (not just enable/user EXEC)
Router(config)# privilege exec level 5 show ip route          ! level 5 can run 'show ip route'
Router(config)# privilege exec level 5 show interfaces
Router(config)# username helpdesk privilege 5 secret help_pass  ! helpdesk = level 5 only

# ==================== Console timeout ====================
Router(config)# line console 0
Router(config-line)# exec-timeout 3 0                         ! 3 min idle logout on console
Router(config-line)# exit

# Verify
Router# show users                                            ! who is connected, which line, idle time
Router# show line vty 0 4                                     ! timeout, transport, access-class
Router# show ip ssh                                           ! version, timeout, retries
```

---

## Layer 6 — Presentation Security (Cryptography)
**Threat surface:** Weak or missing encryption means credentials and data travel in cleartext. Weak keys can be broken. Certificates can be forged.
**PDU:** Data (encoding/encryption).

### Attacks at L6
| Attack | Description |
|---|---|
| **Cleartext credential capture** | Telnet, HTTP, SNMPv1/v2c send passwords in cleartext |
| **Downgrade attack** | Force negotiation to a weaker cipher (e.g., DES instead of AES) |
| **SSL stripping** | MITM downgrades HTTPS to HTTP before it reaches the browser |
| **Weak key attack** | RSA-512 or RSA-1024 is factorable → broken encryption |
| **Certificate forgery (MITM)** | Attacker presents a fake certificate → user trusts attacker's public key |
| **Type 7 password cracking** | Cisco Type 7 (Vigenère cipher) is trivially reversible |

### Cisco CLI Defenses — L6

```
# ==================== Strong password storage ====================
Router(config)# enable secret cisco123                  ! Type 5 (MD5) — never use 'enable password'
Router(config)# username admin algorithm-type scrypt secret adminpass  ! Type 9 (scrypt) — strongest
Router(config)# service password-encryption            ! Type 7 for remaining passwords (weak — use secret)
Router(config)# security passwords min-length 10       ! enforce minimum password length

# ==================== Strong RSA keys for SSH ====================
Router(config)# ip domain-name corp.local
Router(config)# crypto key generate rsa modulus 4096   ! 4096-bit RSA (use ≥2048 minimum)
Router(config)# ip ssh version 2

# ==================== Disable weak SSH ciphers (IOS-XE 16.9+) ====================
Router(config)# ip ssh server algorithm encryption aes256-ctr aes192-ctr aes128-ctr
Router(config)# ip ssh server algorithm mac hmac-sha2-256 hmac-sha2-512
Router(config)# ip ssh server algorithm kex diffie-hellman-group14-sha1

# ==================== IPsec strong crypto ====================
R1(config)# crypto ikev2 proposal STRONG_PROP
R1(config-ikev2-proposal)# encryption aes-cbc-256     ! AES-256 (never DES or 3DES)
R1(config-ikev2-proposal)# integrity sha512           ! SHA-512 (never MD5 or SHA-1)
R1(config-ikev2-proposal)# group 20                   ! ECDH group 20 (384-bit ECC)
R1(config-ikev2-proposal)# exit

# ==================== Disable plaintext management protocols ====================
Router(config)# no service telnet                      ! some IOS versions support this
Router(config)# no ip http server                      ! disable HTTP management
Router(config)# ip http secure-server                  ! enable HTTPS management only
Router(config)# ip http authentication local
Router(config)# no cdp run                             ! stop advertising in cleartext at L2

# Verify
Router# show ip ssh                                   ! cipher suites negotiated
Router# show crypto key mypubkey rsa                  ! key length
Router# show running-config | include password        ! look for any Type 0 (cleartext) passwords
Router# show running-config | include secret          ! confirm secrets are hashed
```

---

## Layer 7 — Application Security
**Threat surface:** Every application protocol (HTTP, DNS, DHCP, SMTP, FTP, SNMP) has known vulnerabilities that can be exploited.
**PDU:** Data (application-layer messages).

### Attacks at L7
| Attack | Description |
|---|---|
| **DNS spoofing / cache poisoning** | Inject fake DNS records → redirect hosts to attacker-controlled IPs |
| **DNS amplification (DDoS)** | Spoof victim IP, send small DNS query → large response floods victim |
| **DHCP starvation / rogue DHCP** | Exhaust pool or run fake DHCP server (also L2 — starts at the frame level) |
| **SMTP relay abuse** | Use open relay to send spam / phishing |
| **SNMP community string brute force** | Try default community strings (public, private) → full device config read/write |
| **HTTP/HTTPS exploits (web attacks)** | SQLi, XSS, CSRF — target web management interfaces |
| **Syslog spoofing** | Inject fake log entries to cover tracks |
| **NTP amplification** | Use `monlist` command → amplify DDoS traffic |
| **Telnet/FTP cleartext credential theft** | Protocol sends credentials in cleartext |

### Cisco CLI Defenses — L7

```
# ==================== Secure SNMP ====================
Router(config)# no snmp-server community public             ! delete default "public" community
Router(config)# no snmp-server community private            ! delete default "private" community

# SNMPv3 with authentication + encryption (the ONLY production-safe choice)
Router(config)# snmp-server view MGMT_VIEW iso included
Router(config)# snmp-server group MGMT_GROUP v3 priv read MGMT_VIEW write MGMT_VIEW
Router(config)# snmp-server user admin MGMT_GROUP v3 auth sha adminauth priv aes 128 adminpriv

# SNMP ACL — only allow queries from NMS host
Router(config)# access-list 60 permit 10.10.10.200
Router(config)# access-list 60 deny any log
Router(config)# snmp-server community netmgmt RO 60         ! even RO community needs an ACL

# ==================== Secure NTP ====================
# NTP authentication prevents rogue NTP server attacks
Router(config)# ntp authenticate
Router(config)# ntp authentication-key 1 md5 ntp_secret
Router(config)# ntp trusted-key 1
Router(config)# ntp server 10.10.10.1 key 1                 ! only sync to authenticated server

# NTP ACL — only allow NTP from known sources
Router(config)# access-list 70 permit host 10.10.10.1
Router(config)# access-list 70 deny any log
Router(config)# ntp access-group peer 70

# ==================== Disable unnecessary services ====================
Router(config)# no service finger                           ! old remote user info service
Router(config)# no service udp-small-servers               ! echo, discard, chargen — all dangerous
Router(config)# no service tcp-small-servers               ! same
Router(config)# no ip bootp server                         ! BOOTP (old DHCP predecessor)
Router(config)# no ip http server                          ! HTTP web management
Router(config)# no ip finger
Router(config)# no ip identd
Router(config)# no service config                          ! auto-load config from TFTP server
Router(config)# no ip source-route                         ! loose/strict source routing — dangerous

# ==================== DHCP protection (also see L2 DHCP snooping) ====================
# Log DHCP conflicts (attackers using conflicting IPs to disrupt service)
Router(config)# ip dhcp conflict logging

# ==================== DNS inspection on ASA (stop DNS amplification + tunneling) ====================
FW1(config)# policy-map type inspect dns DNS_INSPECT_MAP
FW1(config-pmap)# parameters
FW1(config-pmap-p)# message-length maximum 512              ! drop DNS responses > 512 bytes
FW1(config-pmap-p)# dns-guard                               ! one DNS reply per query
FW1(config-pmap-p)# exit
FW1(config-pmap)# exit
FW1(config)# policy-map global_policy
FW1(config-pmap)# class inspection_default
FW1(config-pmap-c)# inspect dns DNS_INSPECT_MAP
FW1(config-pmap-c)# exit

# Verify
Router# show snmp user                                      ! SNMPv3 users configured
Router# show ntp status                                     ! sync state and authentication status
Router# show running-config | include service               ! audit running services
```

---

---

# PART 2 — Switch Security Deep Dive

```
# ==================== Full Switch Hardening Template ====================

# 1. Hostname and management security
SW1(config)# hostname SW1
SW1(config)# enable secret Str0ng!Pass
SW1(config)# username admin algorithm-type scrypt secret Admin!Pass
SW1(config)# security passwords min-length 10
SW1(config)# service password-encryption
SW1(config)# no ip domain-lookup
SW1(config)# banner motd ^
  *** AUTHORIZED ACCESS ONLY ***
  Unauthorized access is a criminal offense.
  All activity is logged and monitored.
^

# 2. SSH only — no Telnet
SW1(config)# ip domain-name corp.local
SW1(config)# crypto key generate rsa modulus 2048
SW1(config)# ip ssh version 2
SW1(config)# ip ssh authentication-retries 2
SW1(config)# ip ssh time-out 30
SW1(config)# line vty 0 4
SW1(config-line)# transport input ssh
SW1(config-line)# login local
SW1(config-line)# exec-timeout 5 0
SW1(config-line)# access-class 50 in
SW1(config-line)# exit
SW1(config)# line console 0
SW1(config-line)# login local
SW1(config-line)# exec-timeout 3 0
SW1(config-line)# exit

# 3. Management ACL
SW1(config)# access-list 50 permit 10.10.10.0 0.0.0.255
SW1(config)# access-list 50 deny any log

# 4. Disable unused ports + put in dead VLAN
SW1(config)# interface range fastethernet 0/10 - 24
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 999
SW1(config-if-range)# switchport nonegotiate
SW1(config-if-range)# shutdown
SW1(config-if-range)# exit

# 5. Port security on used access ports
SW1(config)# interface fastethernet 0/1
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10
SW1(config-if)# switchport nonegotiate
SW1(config-if)# switchport port-security
SW1(config-if)# switchport port-security maximum 1
SW1(config-if)# switchport port-security mac-address sticky
SW1(config-if)# switchport port-security violation shutdown
SW1(config-if)# spanning-tree portfast
SW1(config-if)# spanning-tree bpduguard enable
SW1(config-if)# no cdp enable
SW1(config-if)# exit

# 6. DHCP snooping
SW1(config)# ip dhcp snooping
SW1(config)# ip dhcp snooping vlan 10,20,30
SW1(config)# no ip dhcp snooping information option    ! disable option 82 (causes issues in some topologies)
SW1(config)# interface gigabitethernet 0/1
SW1(config-if)# ip dhcp snooping trust
SW1(config-if)# exit

# 7. Dynamic ARP Inspection
SW1(config)# ip arp inspection vlan 10,20,30
SW1(config)# ip arp inspection validate src-mac dst-mac ip    ! full ARP validation
SW1(config)# interface gigabitethernet 0/1
SW1(config-if)# ip arp inspection trust
SW1(config-if)# exit

# 8. STP hardening
SW1(config)# spanning-tree portfast bpduguard default
SW1(config)# spanning-tree loopguard default
SW1(config)# interface gigabitethernet 0/2
SW1(config-if)# spanning-tree guard root
SW1(config-if)# exit

# 9. Trunk hardening
SW1(config)# interface gigabitethernet 0/1
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport nonegotiate
SW1(config-if)# switchport trunk native vlan 999
SW1(config-if)# switchport trunk allowed vlan 10,20,30
SW1(config-if)# switchport trunk allowed vlan remove 1
SW1(config-if)# exit

# 10. Disable global services
SW1(config)# no cdp run
SW1(config)# no lldp run
SW1(config)# no service finger
SW1(config)# no service tcp-small-servers
SW1(config)# no service udp-small-servers
SW1(config)# no ip http server
SW1(config)# no ip source-route

# 11. Logging
SW1(config)# logging buffered 16384 informational
SW1(config)# logging host 10.10.10.200
SW1(config)# logging trap informational
SW1(config)# service timestamps log datetime msec localtime show-timezone
SW1# write memory
```

---

---

# PART 3 — Router & Firewall Security Deep Dive

```
# ==================== Full Router Hardening Template ====================

# 1. Basic hardening (same as switch — hostname, passwords, SSH, banner)
#    ... (see Part 2 steps 1-3 above)

# 2. Interface security
R1(config)# interface gigabitethernet 0/1               ! WAN interface
R1(config-if)# no ip redirects
R1(config-if)# no ip unreachables
R1(config-if)# no ip proxy-arp
R1(config-if)# ip verify unicast source reachable-via rx ! uRPF strict (stop IP spoofing)
R1(config-if)# exit

# 3. Control Plane Policing (CoPP) — protect the router's CPU from floods
# Without CoPP, an attacker can flood the router with packets that require CPU processing
# (OSPF hello floods, Telnet storms, ICMP floods) and crash it.

R1(config)# access-list 110 permit icmp any any
R1(config)# access-list 111 permit ospf any any
R1(config)# access-list 112 permit tcp any any eq 22    ! SSH
R1(config)# access-list 113 permit tcp any any eq 179   ! BGP

R1(config)# class-map match-all CM_ICMP
R1(config-cmap)# match access-group 110
R1(config-cmap)# exit
R1(config)# class-map match-all CM_ROUTING
R1(config-cmap)# match access-group 111
R1(config-cmap)# exit
R1(config)# class-map match-all CM_SSH
R1(config-cmap)# match access-group 112
R1(config-cmap)# exit

R1(config)# policy-map COPP_POLICY
R1(config-pmap)# class CM_ICMP
R1(config-pmap-c)# police rate 128000 bps              ! limit ICMP to 128 Kbps
R1(config-pmap-c)#   conform-action transmit
R1(config-pmap-c)#   exceed-action drop
R1(config-pmap-c)# exit
R1(config-pmap)# class CM_ROUTING
R1(config-pmap-c)# police rate 2000000 bps             ! 2 Mbps for routing protocol traffic
R1(config-pmap-c)#   conform-action transmit
R1(config-pmap-c)#   exceed-action drop
R1(config-pmap-c)# exit
R1(config-pmap)# class CM_SSH
R1(config-pmap-c)# police rate 128000 bps
R1(config-pmap-c)#   conform-action transmit
R1(config-pmap-c)#   exceed-action drop
R1(config-pmap-c)# exit
R1(config-pmap)# class class-default
R1(config-pmap-c)# police rate 500000 bps              ! rate-limit everything else to 500 Kbps
R1(config-pmap-c)#   conform-action transmit
R1(config-pmap-c)#   exceed-action drop
R1(config-pmap-c)# exit
R1(config-pmap)# exit

# Apply CoPP to the control plane
R1(config)# control-plane
R1(config-cp)# service-policy input COPP_POLICY
R1(config-cp)# exit

R1# show policy-map control-plane                       ! CoPP statistics and drop counts

# 4. Routing protocol authentication (see L3 defenses above)

# 5. Border router ACL (inbound on WAN — RFC 1918 / Bogon filtering)
R1(config)# ip access-list extended INGRESS_FILTER
! Block RFC 1918 private addresses arriving from the Internet (spoofed)
R1(config-ext-nacl)# deny ip 10.0.0.0 0.255.255.255 any log
R1(config-ext-nacl)# deny ip 172.16.0.0 0.15.255.255 any log
R1(config-ext-nacl)# deny ip 192.168.0.0 0.0.255.255 any log
! Block loopback addresses
R1(config-ext-nacl)# deny ip 127.0.0.0 0.255.255.255 any log
! Block APIPA (link-local)
R1(config-ext-nacl)# deny ip 169.254.0.0 0.0.255.255 any log
! Block multicast as source
R1(config-ext-nacl)# deny ip 224.0.0.0 15.255.255.255 any log
! Allow everything else
R1(config-ext-nacl)# permit ip any any
R1(config-ext-nacl)# exit

R1(config)# interface gigabitethernet 0/1               ! WAN interface
R1(config-if)# ip access-group INGRESS_FILTER in
R1(config-if)# exit
```

---

---

# PART 4 — Attack Types: Full Catalog

## Reconnaissance Attacks (Information Gathering)
| Attack | Layer | Tool | Mitigation |
|---|---|---|---|
| Ping sweep | L3 | nmap -sP | Block ICMP inbound, rate-limit |
| Port scan (TCP SYN scan) | L4 | nmap -sS | CoPP, ACL, IPS signatures |
| OS fingerprinting | L4–L7 | nmap -O | Normalize TTL, block ICMP timestamps |
| Banner grabbing | L7 | Netcat, Telnet | Disable banners, use SSH, disable unused services |
| SNMP enumeration | L7 | snmpwalk | SNMPv3 only, ACL, delete default communities |
| CDP/LLDP sniffing | L2 | Wireshark | Disable CDP/LLDP on edge ports |
| DNS zone transfer | L7 | dig AXFR | Restrict zone transfers to authorised secondaries |

## Access Attacks
| Attack | Layer | Description | Mitigation |
|---|---|---|---|
| Password brute force | L5–L7 | Try many passwords | Account lockout, SSH retry limit, AAA |
| Dictionary attack | L5–L7 | Try common words | Strong passwords, MFA |
| Rainbow table attack | L6 | Pre-computed hash lookup | Salted hashes (Type 9 scrypt) |
| Man-in-the-Middle (MITM) | L2–L7 | ARP spoofing → intercept | DAI, 802.1X, HTTPS/SSH |
| Replay attack | L3–L7 | Capture and re-send valid packet | IPsec sequence numbers, timestamps |
| Pass-the-hash | L6–L7 | Reuse captured NTLM hash | Kerberos, MFA, network segmentation |
| SQL injection | L7 | Inject SQL into web form | Input validation, WAF, parameterised queries |
| Cross-site scripting (XSS) | L7 | Inject JS into web page | Content-Security-Policy, WAF |

## Denial of Service (DoS / DDoS)
| Attack | Layer | Description | Mitigation |
|---|---|---|---|
| SYN flood | L4 | Half-open TCP connections | TCP Intercept, ASA embryonic limits, SYN cookies |
| UDP flood | L4 | Random UDP to closed ports | Rate-limit UDP inbound, BCP38 (uRPF) |
| ICMP flood (Ping of Death) | L3 | Oversized ICMP fragments | Rate-limit ICMP, CoPP |
| Smurf attack | L3 | ICMP to broadcast + spoofed source | `no ip directed-broadcast` on all interfaces |
| DNS amplification | L7 | Small query → large UDP response | BCP38, rate-limit UDP 53, response rate limiting |
| NTP amplification | L7 | `monlist` command returns massive list | Disable NTP `monlist`, rate-limit UDP 123 |
| HTTP flood | L7 | Millions of legitimate-looking HTTP GET | WAF, rate-limiting, Cloudflare/CDN |
| MAC flood | L2 | Fill CAM table → switch = hub | Port security maximum 1 |
| ARP flood | L2 | Overwhelm switch ARP processing | DAI rate limiting |

## Malware Types
| Type | Description | Cisco Mitigation |
|---|---|---|
| Virus | Attaches to files, needs user action | Zone-Based Firewall + IPS signatures |
| Worm | Self-replicates over network (no user needed) | Network segmentation, IPS, rate-limit |
| Trojan | Looks legitimate, hides malicious function | Botnet filter (ASA), URL filtering |
| Ransomware | Encrypts files, demands payment | Segmentation, ACLs block lateral movement |
| Rootkit | Hides itself in OS — very hard to detect | Network anomaly detection (NetFlow) |
| Spyware | Exfiltrates data silently | DLP, HTTPS inspection, CASB |
| Botnet agent | Infected host used in DDoS / spam campaigns | ASA Botnet Traffic Filter |
| RAT (Remote Access Trojan) | Gives attacker remote control of host | IPS signatures, network anomaly, DNS monitoring |

## Social Engineering
| Attack | Description | Mitigation |
|---|---|---|
| Phishing | Fake email tricks user into credentials | Email filtering, user training, MFA |
| Spear phishing | Targeted phishing with personal details | Same + executive awareness |
| Vishing | Voice call impersonating IT support | Callback verification procedures |
| Smishing | SMS-based phishing | Mobile device policy |
| Pretexting | Fabricated scenario to gain trust | Identity verification processes |
| Tailgating | Follow authorised person through secured door | Physical access control, man-traps |

---

---

# PART 5 — Cisco ASA Security Hardening

```
# ==================== ASA Full Hardening Template ====================

# 1. Management hardening
FW1(config)# hostname FW1
FW1(config)# enable password Str0ng!ASA
FW1(config)# username admin privilege 15 password Admin!ASA
FW1(config)# aaa authentication ssh console LOCAL
FW1(config)# aaa authentication telnet console LOCAL
FW1(config)# aaa authentication enable console LOCAL
FW1(config)# banner login ^
  *** AUTHORIZED ACCESS ONLY ***
^

# 2. SSH only on inside management interface
FW1(config)# crypto key generate rsa modulus 2048
FW1(config)# ssh 10.10.10.0 255.255.255.0 inside       ! only permit SSH from management subnet
FW1(config)# ssh timeout 5
FW1(config)# ssh version 2
FW1(config)# no telnet 0.0.0.0 0.0.0.0 inside         ! no Telnet under any circumstances

# 3. Disable HTTP management (use ASDM over HTTPS only if needed)
FW1(config)# no http server enable                     ! disable ASDM if not needed
# If ASDM is needed:
FW1(config)# http server enable
FW1(config)# http 10.10.10.0 255.255.255.0 inside      ! ASDM accessible from management subnet only

# 4. ICMP management (control what can ping the firewall)
FW1(config)# icmp unreachable rate-limit 1 burst-size 1    ! rate-limit ICMP unreachables
FW1(config)# icmp permit 10.10.10.0 255.255.255.0 inside   ! only let management hosts ping inside
FW1(config)# icmp deny any outside                         ! nobody pings the outside interface

# 5. Fragment handling (stop fragment-based evasion)
FW1(config)# fragment chain 24 outside                 ! max fragment chain length
FW1(config)# fragment timeout 5 outside                ! reassembly timeout
FW1(config)# fragment size 200 outside                 ! max fragments per packet

# 6. AAA on the ASA (use TACACS+ for management commands)
FW1(config)# aaa-server TACACS+ protocol tacacs+
FW1(config-aaa-server-group)# exit
FW1(config)# aaa-server TACACS+ (inside) host 10.10.10.60
FW1(config-aaa-server-host)# key tacacs_secret
FW1(config-aaa-server-host)# exit
FW1(config)# aaa authentication ssh console TACACS+ LOCAL    ! TACACS+ first, local fallback
FW1(config)# aaa authorization command TACACS+               ! every command is authorised

# 7. Logging to syslog
FW1(config)# logging enable
FW1(config)# logging timestamp
FW1(config)# logging buffered informational
FW1(config)# logging trap informational
FW1(config)# logging host inside 10.10.10.200
FW1(config)# logging facility 23                       ! local7 syslog facility

# 8. Threat detection (see advance-cisco.md Section 14)
FW1(config)# threat-detection basic-threat
FW1(config)# threat-detection statistics host
FW1(config)# threat-detection scanning-threat shun

# 9. Disable unnecessary services
FW1(config)# no service resetoutbound                  ! don't send RSTs for dropped outside traffic (reduces info leak)

# Verify
FW1# show version                                      ! ASA OS version, serial, licence
FW1# show running-config                               ! full config audit
FW1# show threat-detection statistics host top 10
FW1# show logging                                      ! syslog buffer
FW1# show ssh sessions                                 ! active SSH management sessions
```

---

---

# PART 6 — Cryptography Fundamentals on Cisco

## Symmetric vs Asymmetric Encryption

| Property | Symmetric (AES) | Asymmetric (RSA/ECDH) |
|---|---|---|
| Key count | 1 shared key | Public + Private key pair |
| Speed | Very fast | Slow (10–1000× slower) |
| Use | Bulk data encryption | Key exchange, signatures |
| Cisco use | IPsec data plane (ESP) | IKE key exchange, SSH, certificates |
| Algorithms | AES-128/256, 3DES (avoid) | RSA-2048/4096, ECDSA, ECDH |

## Hash Functions (Integrity)

| Algorithm | Output | Status |
|---|---|---|
| MD5 | 128-bit | **Broken** — do not use for security |
| SHA-1 | 160-bit | **Weak** — deprecated |
| SHA-256 | 256-bit | **Acceptable** — CCNA standard |
| SHA-384 | 384-bit | Strong |
| SHA-512 | 512-bit | Strong — preferred |

```
# Check what algorithm is used for OSPF auth
R1# show ip ospf interface gigabitethernet 0/0 | include auth

# Check IKEv2 negotiated algorithms
R1# show crypto ikev2 sa detailed
```

## Diffie-Hellman Groups (Key Exchange)

| Group | Bits | Status |
|---|---|---|
| Group 1 | 768-bit | **Broken** |
| Group 2 | 1024-bit | **Weak** |
| Group 5 | 1536-bit | **Weak** |
| Group 14 | 2048-bit | Acceptable minimum |
| Group 19 | 256-bit ECC | Strong (use this or above) |
| Group 20 | 384-bit ECC | Strong |
| Group 21 | 521-bit ECC | Very strong |

```
# Set DH group in IKEv2 (never use groups 1, 2, or 5)
R1(config)# crypto ikev2 proposal SECURE
R1(config-ikev2-proposal)# group 20
R1(config-ikev2-proposal)# exit
```

## Password Type Reference

| Type | Algorithm | Security Level |
|---|---|---|
| Type 0 | Cleartext | **Never use** |
| Type 7 | Vigenère (reversible) | **Very weak** — only use where Type 5/9 unavailable |
| Type 5 | MD5 (salted) | Acceptable |
| Type 8 | PBKDF2-SHA-256 | Strong |
| Type 9 | Scrypt | **Strongest** — use this |

```
# Audit password types in running config
R1# show running-config | include password
# Type 0: password cisco       ← visible plaintext — CHANGE THIS
# Type 7: password 070C285F4D  ← easily reversible
# Type 5: secret $1$...        ← MD5 — acceptable
# Type 9: secret $9$...        ← scrypt — best
```

---

---

# PART 7 — PKI, Certificates & CA on IOS

**PKI (Public Key Infrastructure)** provides certificate-based authentication — stronger than pre-shared keys because a compromised key doesn't require re-keying every device; just revoke the certificate.

```
# ==================== IOS as a Certificate Authority (CA) ====================
# A Cisco router can act as a CA for a small deployment.

# Step 1: Set the clock accurately (certificates have validity periods)
R1# clock set 09:00:00 28 December 2026
R1(config)# ntp server 10.10.10.1

# Step 2: Set hostname and domain (required for key generation)
R1(config)# hostname CA-SERVER
CA-SERVER(config)# ip domain-name corp.local

# Step 3: Generate CA key pair
CA-SERVER(config)# crypto key generate rsa label CA-KEY modulus 2048
CA-SERVER(config)# crypto pki trustpoint CA-CORP
CA-SERVER(ca-trustpoint)# rsakeypair CA-KEY
CA-SERVER(ca-trustpoint)# subject-name CN=CA-CORP,OU=IT,O=Corp,C=US
CA-SERVER(ca-trustpoint)# exit

# Step 4: Enable the CA server
CA-SERVER(config)# crypto pki server CA-CORP
CA-SERVER(cs-server)# issuer-name CN=CA-CORP,OU=IT,O=Corp,C=US
CA-SERVER(cs-server)# grant auto                            ! auto-approve certificate requests
CA-SERVER(cs-server)# lifetime certificate 365             ! certificates valid for 365 days
CA-SERVER(cs-server)# lifetime ca-certificate 3650         ! CA cert valid 10 years
CA-SERVER(cs-server)# no shutdown                          ! start the CA server
CA-SERVER(cs-server)# exit

# ==================== IOS Router getting a certificate from the CA ====================
R1(config)# ip domain-name corp.local
R1(config)# crypto key generate rsa label R1-KEY modulus 2048

R1(config)# crypto pki trustpoint CORP-CA
R1(ca-trustpoint)# enrollment url http://10.10.10.1:80/        ! CA server URL
R1(ca-trustpoint)# subject-name CN=R1,OU=IT,O=Corp,C=US
R1(ca-trustpoint)# rsakeypair R1-KEY
R1(ca-trustpoint)# revocation-check none                       ! in lab — skip CRL check
R1(ca-trustpoint)# exit

# Authenticate the CA (download the CA cert)
R1(config)# crypto pki authenticate CORP-CA

# Enroll (request a certificate for this router)
R1(config)# crypto pki enroll CORP-CA

# Verify
R1# show crypto pki certificates                               ! list certificates and their validity
R1# show crypto pki trustpoints                                ! configured trust anchors
R1# show crypto pki server CA-CORP requests                    ! pending cert requests on CA

# ==================== Use certificates in IKEv2 (instead of PSK) ====================
R1(config)# crypto ikev2 profile CERT_PROFILE
R1(config-ikev2-profile)# match identity remote dn            ! match by Distinguished Name
R1(config-ikev2-profile)# authentication remote rsa-sig       ! peer authenticates with certificate
R1(config-ikev2-profile)# authentication local rsa-sig        ! we authenticate with certificate
R1(config-ikev2-profile)# pki trustpoint CORP-CA              ! which CA to trust
R1(config-ikev2-profile)# exit
```

---

---

# PART 8 — VPN Deep Dive

## IPsec Packet Flow (understand before configuring)

```
Outbound packet flow:
1. Packet arrives at router from inside
2. ACL / crypto map ACE matches the traffic (interesting traffic)
3. IKEv2 Phase 1: ISAKMP SA negotiated (control channel — authenticates peers)
4. IKEv2 Phase 2: IPsec SA negotiated (data channel — cipher, keys)
5. ESP encapsulates and encrypts the packet (AES-256)
6. New IP header added (tunnel mode) or same header used (transport mode)
7. Encrypted packet sent to peer

Inbound packet flow:
1. ESP packet arrives on WAN interface
2. Router decrypts using the IPsec SA
3. Inner IP header reveals true destination
4. Packet forwarded to destination as normal
```

## IPsec Modes

| Mode | Protects | Use case |
|---|---|---|
| **Tunnel mode** | Entire original IP packet (new IP header added) | Site-to-site VPN between routers |
| **Transport mode** | Only the payload (original IP header stays) | Host-to-host, used inside GRE |

## IKEv1 vs IKEv2

| Property | IKEv1 | IKEv2 |
|---|---|---|
| Exchanges | 9 messages (main mode) or 6 (aggressive) | 4 messages (always) |
| Security | Aggressive mode is vulnerable | No weak mode |
| EAP support | No | Yes (for remote access with certificates) |
| NAT-T | Workaround needed | Built-in |
| Recommendation | Legacy — avoid if possible | **Use IKEv2** |

```
# Full IKEv2 site-to-site VPN (from advance-cisco.md, expanded)

# --- R1 side (Site A: 10.10.0.0/16) ---
R1(config)# crypto ikev2 proposal SITE_PROP
R1(config-ikev2-proposal)# encryption aes-cbc-256
R1(config-ikev2-proposal)# integrity sha512
R1(config-ikev2-proposal)# group 20
R1(config-ikev2-proposal)# exit

R1(config)# crypto ikev2 policy SITE_POL
R1(config-ikev2-policy)# proposal SITE_PROP
R1(config-ikev2-policy)# exit

R1(config)# crypto ikev2 keyring SITE_KEYRING
R1(config-ikev2-keyring)# peer SITE_B
R1(config-ikev2-keyring-peer)# address 203.0.114.1
R1(config-ikev2-keyring-peer)# pre-shared-key vpn_psk_site_b
R1(config-ikev2-keyring-peer)# exit
R1(config-ikev2-keyring)# exit

R1(config)# crypto ikev2 profile SITE_PROFILE
R1(config-ikev2-profile)# match identity remote address 203.0.114.1 255.255.255.255
R1(config-ikev2-profile)# authentication remote pre-share
R1(config-ikev2-profile)# authentication local pre-share
R1(config-ikev2-profile)# keyring local SITE_KEYRING
R1(config-ikev2-profile)# exit

R1(config)# crypto ipsec transform-set TS_STRONG esp-aes 256 esp-sha512-hmac
R1(cfg-crypto-trans)# mode tunnel
R1(cfg-crypto-trans)# exit

R1(config)# crypto ipsec profile IPSEC_SITE
R1(ipsec-profile)# set transform-set TS_STRONG
R1(ipsec-profile)# set ikev2-profile SITE_PROFILE
R1(ipsec-profile)# set pfs group20                          ! Perfect Forward Secrecy — new DH for every SA
R1(ipsec-profile)# exit

R1(config)# interface tunnel 0
R1(config-if)# ip address 172.16.100.1 255.255.255.252
R1(config-if)# tunnel source gigabitethernet 0/1
R1(config-if)# tunnel destination 203.0.114.1
R1(config-if)# tunnel mode gre ip
R1(config-if)# tunnel protection ipsec profile IPSEC_SITE
R1(config-if)# exit

R1(config)# ip route 10.20.0.0 255.255.0.0 172.16.100.2    ! route to Site B via tunnel

# Verify
R1# show crypto ikev2 sa                                    ! IKEv2 phase 1 (ISAKMP) SA
R1# show crypto ipsec sa                                    ! IPsec phase 2 SA — encrypts/decrypts count
R1# show crypto session                                     ! summary: UP-ACTIVE = working
R1# show interfaces tunnel 0                                ! tunnel state, counters
R1# ping 10.20.20.1 source 10.10.10.1 repeat 5             ! test traffic through tunnel
```

## Perfect Forward Secrecy (PFS)
**PFS** means each IPsec SA uses a fresh Diffie-Hellman exchange. Without PFS, if an attacker captures the master key, all past and future sessions are compromised. With PFS, compromising one session key exposes only that session.

```
R1(ipsec-profile)# set pfs group20     ! always enable PFS in production
```

---

---

# PART 9 — Identity: AAA, 802.1X, RADIUS, TACACS+

## AAA Framework
**Authentication** = Who are you? (identity)
**Authorization** = What can you do? (permissions)
**Accounting** = What did you do? (audit log)

```
# ==================== Full AAA with TACACS+ for device management ====================
R1(config)# aaa new-model                                   ! MUST be first AAA command

# TACACS+ server group
R1(config)# aaa group server tacacs+ CORP_TACACS
R1(config-sg-tacacs+)# server-private 10.10.10.60 key tacacs_secret
R1(config-sg-tacacs+)# exit

# Authentication: SSH → TACACS+, fall back to local if server down
R1(config)# aaa authentication login DEFAULT group CORP_TACACS local

# Authorization: check every EXEC command against TACACS+
R1(config)# aaa authorization exec DEFAULT group CORP_TACACS local
R1(config)# aaa authorization commands 1 DEFAULT group CORP_TACACS local
R1(config)# aaa authorization commands 15 DEFAULT group CORP_TACACS local
R1(config)# aaa authorization config-commands                ! also auth config-mode commands

# Accounting: log everything to TACACS+
R1(config)# aaa accounting exec DEFAULT start-stop group CORP_TACACS
R1(config)# aaa accounting commands 1 DEFAULT start-stop group CORP_TACACS
R1(config)# aaa accounting commands 15 DEFAULT start-stop group CORP_TACACS
R1(config)# aaa accounting network DEFAULT start-stop group CORP_TACACS

# Apply
R1(config)# line vty 0 4
R1(config-line)# login authentication DEFAULT
R1(config-line)# authorization exec DEFAULT
R1(config-line)# exit

# ==================== 802.1X with RADIUS for endpoint auth ====================
# (Full config in advance-cisco.md Section 11)
SW1(config)# aaa new-model
SW1(config)# aaa authentication dot1x default group radius

SW1(config)# radius server CORP_RADIUS
SW1(config-radius-server)# address ipv4 10.10.10.50 auth-port 1812 acct-port 1813
SW1(config-radius-server)# key radius_secret
SW1(config-radius-server)# exit

SW1(config)# dot1x system-auth-control

# Dynamic VLAN assignment from RADIUS (ISE sends VLAN ID in RADIUS response)
# Cisco ISE sends:
#   Tunnel-Type = VLAN
#   Tunnel-Medium-Type = 802
#   Tunnel-Private-Group-ID = <vlan_id>
# No CLI needed on the switch beyond 802.1X — the RADIUS attributes do it automatically

# Verify
SW1# show authentication sessions                           ! authenticated sessions, assigned VLAN
SW1# show dot1x all                                         ! 802.1X state per port
R1# show tacacs                                             ! TACACS+ server reachability
R1# test aaa group tacacs+ admin cisco123 new-code          ! test AAA credential
```

---

---

# PART 10 — Intrusion Detection & Prevention (IDS/IPS)

## IDS vs IPS

| Property | IDS (Intrusion Detection) | IPS (Intrusion Prevention) |
|---|---|---|
| Placement | Out-of-band (copy of traffic) | Inline (traffic flows through it) |
| Response | Alert only — does NOT block | Alert + block in real time |
| Failure mode | Traffic continues if IDS fails | Traffic may be blocked if IPS fails (fail-open vs fail-closed) |
| Cisco implementation | SPAN port → IDS sensor | Inline interface pair → IPS |

## Detection Methods

| Method | How it works | Strength | Weakness |
|---|---|---|---|
| **Signature-based** | Match known attack patterns | Accurate, low false positive | Misses zero-days |
| **Anomaly-based** | Baseline normal, alert on deviation | Catches zero-days | High false positive rate |
| **Policy-based** | Alert when defined policy is violated | Very precise | Only covers defined scenarios |
| **Reputation-based** | Block known-bad IPs/domains (Cisco Talos) | Automated, global intel | Only catches known bad actors |

```
# ==================== Cisco IOS IPS (signature-based) ====================
R1(config)# ip ips config location flash:/ips
R1(config)# ip ips name IPS_INBOUND
R1(config)# interface gigabitethernet 0/1          ! WAN interface
R1(config-if)# ip ips IPS_INBOUND in
R1(config-if)# exit

# Tune a signature — example: disable false-positive ICMP signature
R1(config)# ip ips signature-definition
R1(config-sigdef)# signature 2004 0
R1(config-sigdef-sig)# status
R1(config-sigdef-sig-status)# retired false
R1(config-sigdef-sig-status)# enabled true
R1(config-sigdef-sig-status)# exit
R1(config-sigdef-sig)# engine
R1(config-sigdef-sig-engine)# event-action produce-alert
R1(config-sigdef-sig-engine)# event-action deny-packet-inline  ! inline block
R1(config-sigdef-sig-engine)# exit
R1(config-sigdef-sig)# exit
R1(config-sigdef)# exit

# ==================== ASA Threat Detection (anomaly-based) ====================
FW1(config)# threat-detection basic-threat
FW1(config)# threat-detection statistics
FW1(config)# threat-detection statistics host
FW1(config)# threat-detection statistics port
FW1(config)# threat-detection statistics protocol
FW1(config)# threat-detection scanning-threat shun   ! auto-block scanning IPs

# ==================== SPAN port for external IDS/IPS sensor ====================
# Mirror traffic to an IDS sensor connected to port Gi0/24
SW1(config)# monitor session 1 source interface fastethernet 0/1 - 10 both  ! source ports
SW1(config)# monitor session 1 destination interface gigabitethernet 0/24   ! IDS port

SW1# show monitor session 1                         ! verify SPAN session config

# Verify IPS
R1# show ip ips configuration
R1# show ip ips statistics
FW1# show threat-detection statistics host top 10
FW1# show shun                                      ! currently blocked IPs
```

---

---

# PART 11 — Security Monitoring: Logging, SNMP, NetFlow, Syslog

## Syslog Severity Levels (know all 8)

| Level | Name | Meaning | Log it? |
|---|---|---|---|
| 0 | Emergencies | System unusable | Always |
| 1 | Alerts | Immediate action needed | Always |
| 2 | Critical | Critical conditions | Always |
| 3 | Errors | Error conditions | Always |
| 4 | Warnings | Warning conditions | Yes |
| 5 | Notifications | Normal but significant | Yes |
| 6 | Informational | Informational | Yes (not to console in production) |
| 7 | Debugging | Debug-level detail | **Never in production** |

```
# ==================== Syslog configuration ====================
R1(config)# logging buffered 65536 informational          ! local buffer — 64KB
R1(config)# logging host 10.10.10.200                     ! syslog server
R1(config)# logging trap warnings                         ! send severity 4 and above
R1(config)# logging source-interface loopback0            ! consistent source IP for all logs
R1(config)# logging origin-id hostname                    ! include device hostname in syslog
R1(config)# service timestamps log datetime msec localtime show-timezone
R1(config)# service timestamps debug datetime msec localtime show-timezone

# Log ACL hits (critical for security monitoring)
R1(config)# access-list 110 deny ip 10.0.0.0 0.255.255.255 any log
#                                                                ^^^ every match generates a syslog

# ==================== NetFlow for traffic analysis ====================
R1(config)# ip flow-export version 9
R1(config)# ip flow-export destination 10.10.10.200 2055
R1(config)# ip flow-export source loopback0
R1(config)# ip flow-cache timeout active 1
R1(config)# ip flow-cache timeout inactive 15
R1(config)# interface gigabitethernet 0/0
R1(config-if)# ip flow ingress
R1(config-if)# ip flow egress
R1(config-if)# exit
R1(config)# interface gigabitethernet 0/1
R1(config-if)# ip flow ingress
R1(config-if)# ip flow egress
R1(config-if)# exit

# ==================== SNMP Traps for security events ====================
R1(config)# snmp-server enable traps snmp linkdown linkup
R1(config)# snmp-server enable traps config                 ! config change alert
R1(config)# snmp-server enable traps cpu threshold rising 85 interval 60
R1(config)# snmp-server enable traps envmon                 ! temperature, power alerts
R1(config)# snmp-server enable traps bgp
R1(config)# snmp-server enable traps ospf state-change
R1(config)# snmp-server enable traps aaa_server
R1(config)# snmp-server host 10.10.10.200 version 3 priv admin

# Verify
R1# show logging                                           ! syslog buffer
R1# show ip cache flow                                     ! NetFlow cache
R1# show snmp                                              ! SNMP statistics
```

---

---

# PART 12 — Incident Response & Forensics CLI

```
# ==================== When you suspect a device is compromised ====================

# Step 1: Capture current state BEFORE making changes
R1# show version > flash:/forensics-version.txt
R1# show running-config > flash:/forensics-runconfig.txt
R1# show ip route > flash:/forensics-routes.txt
R1# show ip arp > flash:/forensics-arp.txt
R1# show ip nat translations > flash:/forensics-nat.txt
R1# show users > flash:/forensics-users.txt
R1# show line > flash:/forensics-lines.txt
R1# show tcp brief > flash:/forensics-tcp.txt           ! active TCP sessions
R1# show ip sockets > flash:/forensics-sockets.txt     ! open IP sockets (listening services)
R1# show processes cpu > flash:/forensics-cpu.txt
R1# show logging > flash:/forensics-logs.txt

# Step 2: Look for unexpected open services
R1# show ip sockets                                    ! any unexpected listening ports?
R1# show control-plane host open-ports                 ! management plane open ports

# Step 3: Look for unexpected users / sessions
R1# show users                                         ! who is currently logged in?
R1# show aaa sessions                                  ! AAA-authenticated sessions
# Kick an unauthorized user off:
R1# clear line vty 2                                   ! disconnect whoever is on vty 2

# Step 4: Look for unexpected routes (route injection)
R1# show ip route | include ^O E                       ! external OSPF routes — expected?
R1# show ip route | include ^B                         ! BGP routes — expected prefixes?
R1# show ip bgp neighbors | include BGP state          ! are BGP sessions to expected peers only?

# Step 5: Look for unexpected config changes
R1# show archive log config all                        ! config change history (if archive enabled)
R1(config)# archive
R1(config-archive)# log config
R1(config-archive-log-cfg)# logging enable
R1(config-archive-log-cfg)# notify syslog              ! send config change to syslog
R1(config-archive-log-cfg)# hidekeys                   ! don't log passwords in diff
R1(config-archive-log-cfg)# exit
R1(config-archive)# exit

# Step 6: Packet capture on device (Embedded Packet Capture)
R1(config)# ip access-list extended FORENSIC_CAP
R1(config-ext-nacl)# permit ip any any
R1(config-ext-nacl)# exit
R1# monitor capture FORENSIC access-list FORENSIC_CAP interface gigabitethernet 0/1 both
R1# monitor capture FORENSIC buffer size 10            ! 10MB buffer
R1# monitor capture FORENSIC start
! ... let it run, then stop ...
R1# monitor capture FORENSIC stop
R1# monitor capture FORENSIC export flash:/forensic-cap.pcap
R1# show monitor capture FORENSIC buffer brief

# Step 7: Isolate the compromised device
# Option A: Null-route the attacker's IP
R1(config)# ip route 192.0.2.5 255.255.255.255 null0 name ISOLATE_ATTACKER

# Option B: Shut the interface (most extreme — only if device itself is compromised)
R1(config)# interface gigabitethernet 0/1
R1(config-if)# shutdown
R1(config-if)# exit
```

---

---

# PART 13 — Hardening Checklist

## Switch Hardening Checklist

```
[ ] Hostname set, enable secret configured (Type 9 scrypt)
[ ] SSH v2 configured, Telnet disabled on all VTY lines
[ ] VTY access-class restricts SSH to management subnet only
[ ] Console exec-timeout set (3-5 minutes)
[ ] VTY exec-timeout set (5-10 minutes)
[ ] No CDP on external-facing or untrusted ports
[ ] No LLDP if Cisco-only environment
[ ] All unused ports: shutdown + assigned to dead VLAN 999
[ ] All used access ports: port-security maximum 1, sticky, shutdown on violation
[ ] DHCP snooping enabled on user VLANs
[ ] DHCP snooping trust on uplink only
[ ] Dynamic ARP Inspection enabled on user VLANs
[ ] DAI trust on uplink only
[ ] STP: root primary/secondary set explicitly
[ ] PortFast + BPDU Guard on all access ports
[ ] Root Guard on downlinks toward access layer
[ ] Loop Guard enabled globally
[ ] Trunk native VLAN changed to unused VLAN 999
[ ] Trunk allowed VLANs explicitly listed (not 'all')
[ ] VLAN 1 removed from trunk allowed list
[ ] DTP disabled (switchport nonegotiate) on all ports
[ ] SNMPv3 configured, default communities removed
[ ] Logging enabled, timestamps configured, syslog server set
[ ] NTP authenticated and synchronised
[ ] write memory — config saved
```

## Router Hardening Checklist

```
[ ] All items from switch checklist (hostname, SSH, AAA, logging, NTP)
[ ] no ip redirects on all interfaces
[ ] no ip unreachables on external interfaces
[ ] no ip proxy-arp on all interfaces
[ ] no ip source-route globally
[ ] uRPF (ip verify unicast source reachable-via rx) on WAN interfaces
[ ] OSPF MD5 authentication on all OSPF interfaces
[ ] EIGRP MD5 key chain authentication
[ ] BGP TCP MD5 authentication on all BGP peers
[ ] BGP prefix filtering (prefix-list) on all eBGP peers
[ ] RFC 1918 / Bogon filter ACL on WAN interface inbound
[ ] CoPP policy applied to control-plane
[ ] No unnecessary services (finger, tcp-small-servers, udp-small-servers, bootp, source-route)
[ ] HTTP management disabled (ip no http server), HTTPS only if needed
[ ] ACL on VTY lines (access-class)
[ ] Archive log config enabled (config change auditing)
[ ] write memory — config saved
```

## ASA Hardening Checklist

```
[ ] Enable password set, local admin user configured
[ ] SSH allowed from management subnet only, Telnet disabled
[ ] SSH v2 only, timeout and retry limits set
[ ] AAA with TACACS+ for management auth/authz/accounting
[ ] ASDM (HTTP) disabled unless actively managed by GUI
[ ] All interfaces: nameif, security-level, IP address, no shutdown
[ ] Default route configured toward ISP
[ ] Explicit access-list on outside interface (deny by default is not enough — log it)
[ ] NAT configured (PAT for inside, static for DMZ servers)
[ ] Application inspection configured (HTTP, DNS, SMTP, SIP)
[ ] Threat detection: basic + statistics + scanning shun
[ ] Botnet traffic filter enabled (if licensed)
[ ] Fragment handling configured to prevent evasion
[ ] ICMP to outside interface: deny any
[ ] Logging: buffered + syslog server + timestamps
[ ] Failover configured (if second ASA available)
[ ] write memory
```

---

---

# PART 14 — Full OSI Threat & Defense Matrix

> This is the complete reference. Every attack has a layer, a Cisco mitigation, and a verification command.

---

## Layer 1 — Physical

| Threat | Attack Name | Cisco Mitigation | Verify |
|---|---|---|---|
| Rogue device plugged in | Physical access | Shutdown unused ports, 802.1X | `show interfaces status` |
| Console password bypass | ROMMON attack | `no service password-recovery`, physical lock | Console login required |
| Cable tap | Passive wiretap | Fibre (harder to tap), encryption (IPsec) at L3 | N/A — physical control |
| Power attack | UPS disruption | Redundant power, UPS, physical security | `show env power` |

---

## Layer 2 — Data Link

| Threat | Attack Name | Cisco Mitigation | Verify |
|---|---|---|---|
| CAM table overflow | MAC flooding | `switchport port-security maximum 1` | `show port-security` |
| MAC impersonation | MAC spoofing | Port security sticky + DAI | `show ip arp inspection stats` |
| Access all VLANs | VLAN hopping (DTP) | `switchport nonegotiate`, hard-code access mode | `show interfaces switchport` |
| Access other VLANs | Double-tag VLAN hop | Native VLAN ≠ 1, change to 999 | `show interfaces trunk` |
| Become root bridge | STP manipulation | BPDU Guard, Root Guard | `show spanning-tree inconsistentports` |
| MITM on LAN | ARP poisoning | Dynamic ARP Inspection (DAI) | `show ip arp inspection stats` |
| No IPs for hosts | DHCP starvation | DHCP snooping + rate limit | `show ip dhcp snooping stats` |
| Fake default gateway | Rogue DHCP | DHCP snooping trust on uplink only | `show ip dhcp snooping binding` |
| Network map | CDP reconnaissance | `no cdp enable` on edge ports | `show cdp neighbors` (should be empty) |

---

## Layer 3 — Network

| Threat | Attack Name | Cisco Mitigation | Verify |
|---|---|---|---|
| Fake source IP | IP spoofing | uRPF (`ip verify unicast source`) | `show ip verify statistics` |
| Traffic redirection | ICMP redirect | `no ip redirects` | `show ip interface` |
| Route stealing | OSPF injection | OSPF MD5 auth | `show ip ospf neighbor` |
| Internet hijacking | BGP hijacking | BGP MD5 + prefix-list filtering | `show ip bgp 203.0.113.0/24` |
| Flood via broadcast | Smurf attack | `no ip directed-broadcast` on all interfaces | `show running-config \| include directed` |
| Recon / mapping | Ping sweep | CoPP rate-limit ICMP, `no ip unreachables` | `show policy-map control-plane` |

---

## Layer 4 — Transport

| Threat | Attack Name | Cisco Mitigation | Verify |
|---|---|---|---|
| TCP server crash | SYN flood | TCP Intercept / ASA embryonic limits | `show tcp intercept statistics` |
| Find open ports | Port scan | CoPP, ACL, IPS signatures | `show ip ips statistics` |
| Take over session | TCP hijack | IPsec (sequence number protection) | `show crypto ipsec sa` |
| Saturate bandwidth | UDP flood | Rate-limit UDP inbound, BCP38/uRPF | `show ip verify statistics` |
| Bypass ACL | Fragmented attack | ASA fragment handling, IPS | `show fragment` |

---

## Layer 5 — Session

| Threat | Attack Name | Cisco Mitigation | Verify |
|---|---|---|---|
| Credential theft | Telnet sniff | SSH only (`transport input ssh`) | `show ip ssh` |
| Lock out admin | VTY exhaustion | `access-class` ACL, `exec-timeout` | `show users`, `show line` |
| Guess password | SSH brute force | `ip ssh authentication-retries 2`, AAA lockout | `show aaa sessions` |
| Unattended session | Console piggybacking | `exec-timeout 3 0` on all lines | `show line` |

---

## Layer 6 — Presentation

| Threat | Attack Name | Cisco Mitigation | Verify |
|---|---|---|---|
| Read credentials | Cleartext password | `enable secret`, `service password-encryption` | `show run \| include password` |
| Crack weak hash | Type 7 / MD5 attack | `algorithm-type scrypt` (Type 9) | `show run \| include secret` |
| Break encryption | Weak cipher | AES-256, SHA-512, DH group 20+ | `show crypto ikev2 sa detailed` |
| Fake certificate | Cert forgery/MITM | PKI with CA, certificate validation | `show crypto pki certificates` |
| Old protocol | SSL/TLS downgrade | `ip ssh version 2`, IKEv2 only | `show ip ssh` |

---

## Layer 7 — Application

| Threat | Attack Name | Cisco Mitigation | Verify |
|---|---|---|---|
| Read all configs | SNMP v1/v2c sniff | SNMPv3 priv, delete default communities | `show snmp user` |
| DNS redirection | DNS spoofing | DNSSEC (client), ASA DNS inspection | `show service-policy inspect dns` |
| Flood via DNS | DNS amplification | ASA DNS max-length 512, BCP38 | `show service-policy inspect dns` |
| Wrong time | NTP spoofing | NTP authentication | `show ntp status` |
| Fake logs | Syslog spoofing | Syslog over TLS (IOS-XE), ACL on syslog port | `show logging` |
| Known malware | Botnet C&C traffic | ASA Botnet Traffic Filter (Cisco Talos) | `show dynamic-filter statistics` |
| Session credentials | Web attacks | HTTPS only, WAF, disable HTTP | `show ip http server status` |

---

---

# Quick Reference — Security Command Map

```
# ===== FIND WHAT IS WRONG (read-only, safe to run) =====
show interfaces status                # L1: port up/down, speed, duplex
show interfaces fastethernet 0/1      # L1: error counters (CRC, runts, input errors)
show vlan brief                       # L2: VLAN membership
show mac address-table                # L2: CAM table (look for unexpected MACs)
show spanning-tree                    # L2: root bridge, blocked ports
show port-security                    # L2: secured ports, violations
show ip dhcp snooping binding         # L2/L3: trusted DHCP table
show ip arp inspection statistics     # L2: ARP drop counts
show ip interface brief               # L3: IP address, line/protocol status
show ip route                         # L3: routing table
show ip verify statistics             # L3: uRPF drops
show access-lists                     # L3/L4: ACL hit counts
show tcp intercept statistics         # L4: SYN flood protection stats
show users                            # L5: who is logged in
show line                             # L5: VTY/console config and timeouts
show ip ssh                           # L6: SSH version, cipher, retries
show crypto pki certificates          # L6: certificate validity
show crypto ikev2 sa                  # L6: IKEv2 phase 1 state
show crypto ipsec sa                  # L6: IPsec phase 2 — encryptions/decryptions
show snmp user                        # L7: SNMPv3 users
show ntp status                       # L7: time sync state
show logging                          # L7: local log buffer
show ip dhcp binding                  # L7: DHCP leases
show ip ips statistics                # L7: IPS hit counts
show threat-detection statistics host top 10   # L7: ASA — top attacking hosts
show shun                             # L7: ASA auto-blocked IPs
show dynamic-filter statistics        # L7: ASA botnet filter

# ===== TROUBLESHOOT THE CHAIN (bottom-up) =====
# L1: show interfaces → errors?
# L2: show vlan brief → right VLAN? show spanning-tree → blocking?
# L3: show ip route → route exists? ping → reachable?
# L4: show access-lists → ACL hit on deny line? show ip nat translations → NAT working?
# L5: show users → VTY busy? show ip ssh → SSH enabled?
# L6: show crypto ipsec sa → tunnel encrypting? show ip ssh → cipher negotiated?
# L7: show ip dhcp binding → got IP? show ntp status → time synced? show logging → errors?
```

---

> **The Golden Security Rule:**
> Defense in depth — no single control is enough.
> L1: physical locks → L2: port security + DAI + DHCP snooping → L3: ACLs + uRPF + routing auth →
> L4: TCP Intercept + stateful firewall → L5: SSH only + exec-timeout + VTY ACL →
> L6: AES-256 + PKI + strong password types → L7: SNMPv3 + NTP auth + logging + IPS.
> Attackers only need to break **one** layer. You need to hold **all seven**.
