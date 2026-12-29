# Missing Gaps Analysis & Reference — ccna-lab

> **What this file is:** A full audit of the four existing lab files
> (`cli-noted.md`, `day4-cli.md`, `advance-cisco.md`, `complete-cyber.md`)
> with every gap identified and filled in here with complete CLI, theory,
> and OSI mapping so the lab folder is comprehensive end-to-end.

---

## Audit Summary

| File | What it covers | What it misses |
|---|---|---|
| `cli-noted.md` | IOS modes, all 7 OSI layers mapped to CLI | IPv6 CLI, WAN serial, wireless |
| `day4-cli.md` | Switch/router/ASA fundamentals, sections 1–30 | IPv6 routing, PPP/HDLC, WLAN, lab scenarios |
| `advance-cisco.md` | HSRP, EIGRP, BGP, OSPF multi-area, QoS, MPLS, VPN, AAA, SDN concepts | IPv6 deep dive, PPP/WAN, wireless detailed CLI |
| `complete-cyber.md` | Full security model L1–L7, attacks, hardening, PKI, VPN, AAA, IPS | Wireless security (WPA2/WPA3, rogue AP), IPv6 security (RA Guard, SEND) |

---

## Gap 1 — IPv6 Addressing & Routing
**OSI: L3 (Network)**
**Missing from:** All four files (only mentioned as a protocol name in lists)

IPv6 is on the CCNA exam and is increasingly deployed. Every concept from IPv4 (addressing, subnetting, routing, DHCP, ACLs) has an IPv6 equivalent with different syntax.

### IPv6 Address Types

| Type | Range | Use |
|---|---|---|
| Global Unicast | `2000::/3` | Publicly routable (like IPv4 public) |
| Link-Local | `FE80::/10` | Same link only — auto-configured, never routed |
| Unique Local | `FC00::/7` | Private (like RFC 1918) |
| Multicast | `FF00::/8` | One-to-many (replaces broadcast) |
| Loopback | `::1/128` | Same as 127.0.0.1 |
| Unspecified | `::` | Same as 0.0.0.0 |

### Key IPv6 Multicast Addresses (must know)

| Address | Purpose |
|---|---|
| `FF02::1` | All nodes on the link |
| `FF02::2` | All routers on the link |
| `FF02::5` | All OSPFv3 routers |
| `FF02::6` | All OSPFv3 DRs |
| `FF02::9` | All RIPng routers |
| `FF02::A` | All EIGRPv6 routers |

```
# ==================== Enable IPv6 on a router ====================
R1(config)# ipv6 unicast-routing                        ! MUST enable — off by default

# Assign a global unicast address to an interface
R1(config)# interface gigabitethernet 0/0
R1(config-if)# ipv6 address 2001:db8:1:1::1/64         ! manual assignment
R1(config-if)# ipv6 address FE80::1 link-local          ! manual link-local (best practice)
R1(config-if)# no shutdown
R1(config-if)# exit

# EUI-64 — auto-generate the host portion from the MAC address
R1(config)# interface gigabitethernet 0/1
R1(config-if)# ipv6 address 2001:db8:2:2::/64 eui-64   ! /64 required; host bits derived from MAC
R1(config-if)# exit

# SLAAC (Stateless Address Autoconfiguration) — hosts generate their own address
# The router sends Router Advertisements (RA); no DHCP server needed
R1(config)# interface gigabitethernet 0/0
R1(config-if)# ipv6 address 2001:db8:1:1::1/64
R1(config-if)# ipv6 nd ra-interval 30                  ! send RA every 30 seconds
R1(config-if)# exit

# IPv6 static default route
R1(config)# ipv6 route ::/0 2001:db8:99::1             ! ::/0 is IPv6 default route

# IPv6 static host route
R1(config)# ipv6 route 2001:db8:2::/48 gigabitethernet 0/1 FE80::2  ! via link-local next-hop

# Verify
R1# show ipv6 interface brief              ! IPv6 addresses and status per interface
R1# show ipv6 route                        ! IPv6 routing table (C=connected S=static O=OSPFv3)
R1# show ipv6 neighbors                    ! NDP neighbor table (IPv6 equivalent of ARP table)
R1# ping ipv6 2001:db8:2:2::1             ! IPv6 ICMP echo test
R1# traceroute ipv6 2001:db8:2:2::1       ! IPv6 hop-by-hop trace
```

**OSI connection:** IPv6 operates at L3. NDP (Neighbor Discovery Protocol) replaces ARP — it uses ICMPv6 messages (Neighbor Solicitation / Neighbor Advertisement) which are L3 ICMPv6 packets sent to L2 multicast addresses.

---

### OSPFv3 (OSPF for IPv6)
**OSI: L3 — same as OSPFv2 but runs over IPv6**

```
# Enable OSPFv3 process
R1(config)# ipv6 router ospf 1
R1(config-rtr)# router-id 1.1.1.1                      ! still uses 32-bit dotted decimal ID
R1(config-rtr)# passive-interface gigabitethernet 0/0.10
R1(config-rtr)# exit

# Enable OSPFv3 per interface (not via network statement like OSPFv2)
R1(config)# interface gigabitethernet 0/0
R1(config-if)# ipv6 ospf 1 area 0                      ! attach interface to OSPFv3 process 1, area 0
R1(config-if)# exit

R1(config)# interface gigabitethernet 0/1
R1(config-if)# ipv6 ospf 1 area 0
R1(config-if)# exit

# Verify
R1# show ipv6 ospf neighbor                ! OSPFv3 adjacencies
R1# show ipv6 ospf database                ! OSPFv3 LSDB
R1# show ipv6 route ospf                   ! routes from OSPFv3 (marked O)
```

---

### EIGRPv6 (EIGRP for IPv6)
**OSI: L3**

```
# Enable EIGRPv6 (also configured per-interface, not via network statement)
R1(config)# ipv6 router eigrp 100
R1(config-rtr)# eigrp router-id 1.1.1.1
R1(config-rtr)# no shutdown                            ! EIGRPv6 is shutdown by default
R1(config-rtr)# exit

R1(config)# interface gigabitethernet 0/0
R1(config-if)# ipv6 eigrp 100
R1(config-if)# exit

# Verify
R1# show ipv6 eigrp neighbors
R1# show ipv6 eigrp topology
R1# show ipv6 route eigrp
```

---

### DHCPv6 (Stateful and Stateless)
**OSI: L7 (Application) over L4 UDP 546/547**

| Mode | Description | Router sends | Host gets |
|---|---|---|---|
| **SLAAC only** | Host builds full address from RA prefix | Prefix in RA | Address + gateway (no DNS) |
| **SLAAC + Stateless DHCPv6** | Host builds address, gets DNS from DHCPv6 | RA with O-flag=1 | Address + DNS |
| **Stateful DHCPv6** | DHCPv6 assigns full address (like DHCPv4) | RA with M-flag=1 | Full address + DNS from server |

```
# Stateful DHCPv6 server on a router
R1(config)# ipv6 dhcp pool IPV6_POOL
R1(config-dhcpv6)# address prefix 2001:db8:1:1::/64 lifetime 3600 1800
R1(config-dhcpv6)# dns-server 2001:4860:4860::8888    ! Google IPv6 DNS
R1(config-dhcpv6)# domain-name corp.local
R1(config-dhcpv6)# exit

R1(config)# interface gigabitethernet 0/0
R1(config-if)# ipv6 dhcp server IPV6_POOL             ! attach pool to interface
R1(config-if)# ipv6 nd managed-config-flag            ! set M-flag=1 → hosts use DHCPv6 for address
R1(config-if)# ipv6 nd other-config-flag              ! set O-flag=1 → hosts use DHCPv6 for DNS only
R1(config-if)# exit

# DHCPv6 relay (forward DHCPv6 across routed boundary — like ip helper-address for IPv4)
R1(config)# interface vlan 10
R1(config-if)# ipv6 dhcp relay destination 2001:db8:3:3::100   ! DHCPv6 server address
R1(config-if)# exit

# Verify
R1# show ipv6 dhcp pool                               ! pool utilisation
R1# show ipv6 dhcp binding                            ! assigned addresses
R1# show ipv6 dhcp interface gigabitethernet 0/0      ! server/relay config per interface
```

---

### IPv6 ACLs
**OSI: L3–L4**

```
# IPv6 uses named ACLs only (no numbered)
R1(config)# ipv6 access-list BLOCK_TELNET_V6
R1(config-ipv6-acl)# deny tcp any any eq 23            ! block Telnet
R1(config-ipv6-acl)# permit ipv6 any any               ! allow everything else
R1(config-ipv6-acl)# exit

# Apply to interface
R1(config)# interface gigabitethernet 0/1
R1(config-if)# ipv6 traffic-filter BLOCK_TELNET_V6 in
R1(config-if)# exit

# Implicit denies in IPv6 ACLs:
# IPv6 ACLs automatically add these at the end:
#   permit icmp any any nd-na
#   permit icmp any any nd-ns
# These allow NDP (Neighbor Discovery) which is essential — without them, communication breaks.

# Verify
R1# show ipv6 access-list                              ! IPv6 ACL entries and hit counts
```

---

### IPv6 Security — RA Guard & DHCPv6 Guard
**OSI: L2–L3**

```
# RA Guard — block fake Router Advertisements from hosts (similar to DHCP snooping)
# A rogue host sending RA can redirect all traffic on the VLAN through itself
SW1(config)# ipv6 nd raguard policy BLOCK_RA
SW1(config-nd-raguard)# device-role host               ! ports with this policy cannot send RAs
SW1(config-nd-raguard)# exit

SW1(config)# interface fastethernet 0/1
SW1(config-if)# ipv6 nd raguard attach-policy BLOCK_RA
SW1(config-if)# exit

# DHCPv6 Guard — block rogue DHCPv6 servers (like DHCP snooping for IPv6)
SW1(config)# ipv6 dhcp guard policy CLIENT_PORTS
SW1(config-dhcp-guard)# device-role client             ! these ports cannot act as DHCPv6 servers
SW1(config-dhcp-guard)# exit

SW1(config)# interface fastethernet 0/1
SW1(config-if)# ipv6 dhcp guard attach-policy CLIENT_PORTS
SW1(config-if)# exit

# IPv6 Snooping (Binding Table — like DHCP snooping binding for IPv6)
SW1(config)# ipv6 snooping policy SNOOP_POLICY
SW1(config-ipv6-snooping)# exit
SW1(config)# interface fastethernet 0/1
SW1(config-if)# ipv6 snooping attach-policy SNOOP_POLICY
SW1(config-if)# exit

# Verify
SW1# show ipv6 nd raguard policy BLOCK_RA
SW1# show ipv6 snooping binding                        ! IPv6 binding table (like show ip dhcp snooping binding)
```

---

## Gap 2 — WAN Technologies (PPP, HDLC, Serial Links)
**OSI: L1–L2**
**Missing from:** All four files

Serial point-to-point WAN links use L2 encapsulation — HDLC (default on Cisco) or PPP. These appear on the CCNA exam and in real lab environments (GNS3 serial links).

### HDLC vs PPP

| Property | HDLC (Cisco) | PPP |
|---|---|---|
| Standard | Cisco proprietary | Open (RFC 1661) |
| Multi-vendor | No | Yes |
| Authentication | None | CHAP or PAP |
| Compression | No | Yes |
| Multi-link | No | Yes (MLP) |
| IP control | Via SLARP | Via IPCP |

```
# ==================== HDLC (default on Cisco serial interfaces) ====================
R1(config)# interface serial 0/0/0
R1(config-if)# encapsulation hdlc                      ! Cisco default — usually no need to set
R1(config-if)# ip address 10.0.0.1 255.255.255.252
R1(config-if)# bandwidth 1544                          ! T1 = 1.544 Mbps (affects routing metric)
R1(config-if)# clock rate 64000                        ! set only on DCE end (use 'show controllers' to find DCE)
R1(config-if)# no shutdown
R1(config-if)# exit

# Check which end is DCE (clock source)
R1# show controllers serial 0/0/0 | include DCE|DTE

# ==================== PPP — basic ====================
R1(config)# interface serial 0/0/0
R1(config-if)# encapsulation ppp                       ! change from HDLC to PPP
R1(config-if)# ip address 10.0.0.1 255.255.255.252
R1(config-if)# no shutdown
R1(config-if)# exit

# ==================== PPP with CHAP Authentication ====================
# CHAP (Challenge Handshake Authentication Protocol) — sends hashed challenge, not password
# Both ends must have matching usernames/passwords

R1(config)# username R2 password ppp_secret            ! username = hostname of remote router
R1(config)# interface serial 0/0/0
R1(config-if)# encapsulation ppp
R1(config-if)# ppp authentication chap                 ! enable CHAP on this link
R1(config-if)# exit

# On R2:
R2(config)# username R1 password ppp_secret            ! must match R1's password
R2(config)# interface serial 0/0/0
R2(config-if)# encapsulation ppp
R2(config-if)# ppp authentication chap
R2(config-if)# exit

# ==================== PPP with PAP Authentication ====================
# PAP (Password Authentication Protocol) — sends username/password in cleartext — INSECURE
R1(config)# interface serial 0/0/0
R1(config-if)# encapsulation ppp
R1(config-if)# ppp authentication pap
R1(config-if)# ppp pap sent-username R1 password ppp_secret
R1(config-if)# exit

# ==================== Multilink PPP (MLP) — bundle multiple serial links ====================
R1(config)# interface multilink 1
R1(config-if)# ip address 10.0.0.1 255.255.255.252
R1(config-if)# ppp multilink group 1
R1(config-if)# exit

R1(config)# interface serial 0/0/0
R1(config-if)# encapsulation ppp
R1(config-if)# ppp multilink
R1(config-if)# ppp multilink group 1
R1(config-if)# no shutdown
R1(config-if)# exit

R1(config)# interface serial 0/0/1
R1(config-if)# encapsulation ppp
R1(config-if)# ppp multilink
R1(config-if)# ppp multilink group 1
R1(config-if)# no shutdown
R1(config-if)# exit

# Verify
R1# show interfaces serial 0/0/0                      ! encapsulation type, LCP/NCP state
R1# show ppp all                                       ! PPP session state, auth status
R1# show ppp multilink                                 ! multilink group members
R1# debug ppp authentication                           ! trace CHAP/PAP exchange (use in lab only)
R1# debug ppp negotiation                              ! LCP/IPCP negotiation trace
```

**OSI connection:** PPP and HDLC operate at L2 — they frame the L3 IP packets for transmission over L1 serial links. CHAP authentication is a L7 concept (credential exchange) implemented within the L2 PPP protocol.

---

## Gap 3 — Wireless LAN (WLAN) Fundamentals
**OSI: L1–L2 (RF physical + 802.11 frame)**
**Missing from:** All four files

Wireless is a significant part of CCNA 200-301. The lab files cover only wired infrastructure.

### Wireless Standards

| Standard | Band | Max Speed | Notes |
|---|---|---|---|
| 802.11a | 5 GHz | 54 Mbps | Old, less interference |
| 802.11b | 2.4 GHz | 11 Mbps | Old, legacy |
| 802.11g | 2.4 GHz | 54 Mbps | Backward compat with b |
| 802.11n (Wi-Fi 4) | 2.4 / 5 GHz | 600 Mbps | MIMO |
| 802.11ac (Wi-Fi 5) | 5 GHz | 3.5 Gbps | MU-MIMO |
| 802.11ax (Wi-Fi 6) | 2.4 / 5 / 6 GHz | 9.6 Gbps | OFDMA, latest standard |

### Wireless Topologies

| Mode | Description |
|---|---|
| **Infrastructure mode** | All clients connect to an AP (Access Point) — most common |
| **Ad-hoc / IBSS** | Direct client-to-client, no AP |
| **BSS (Basic Service Set)** | One AP + its clients |
| **ESS (Extended Service Set)** | Multiple APs with same SSID — seamless roaming |
| **BSSID** | MAC address of the AP radio |
| **SSID** | Network name (up to 32 characters) |

### Wireless Security Standards (know the differences)

| Standard | Encryption | Key Exchange | Status |
|---|---|---|---|
| WEP | RC4 (broken) | Static key | **Never use** — cracked in minutes |
| WPA | TKIP + RC4 | Pre-shared or 802.1X | **Deprecated** |
| WPA2-Personal | AES-CCMP | Pre-shared key (PSK) | Acceptable for home/small office |
| WPA2-Enterprise | AES-CCMP | 802.1X + RADIUS | **Recommended for enterprise** |
| WPA3-Personal | AES-GCMP + SAE | Simultaneous Authentication of Equals | **Best** — no dictionary attacks |
| WPA3-Enterprise | AES-256-GCMP | 802.1X + certificates | **Strongest** |

### Wireless Attacks

| Attack | Description | Mitigation |
|---|---|---|
| **Evil twin AP** | Rogue AP with same SSID lures clients | 802.1X (clients verify server cert), Wireless IDS |
| **De-auth attack** | Send forged de-auth frames to disconnect clients | 802.11w (Management Frame Protection) |
| **WPS brute force** | 8-digit WPS PIN is easy to brute-force | Disable WPS |
| **Packet sniffing** | Capture 802.11 frames in monitor mode | WPA2/WPA3 encryption |
| **KRACK** | Key Reinstallation Attack on WPA2 handshake | Patch all devices |
| **Dictionary attack on WPA2 PSK** | Capture handshake, brute-force PSK offline | Strong PSK (20+ chars), WPA3-SAE |

### Cisco Wireless LAN Controller (WLC) — Key Concepts

```
# A WLC manages multiple Lightweight APs (LAPs) centrally.
# The AP runs only the radio hardware; all 802.11 intelligence is in the WLC.
# They communicate via CAPWAP (Control And Provisioning of Wireless Access Points)
# over UDP ports 5246 (control) and 5247 (data).

# CAPWAP traffic:
# AP boots → discovers WLC (via DHCP option 43, DNS, or broadcast)
# AP joins WLC → forms CAPWAP tunnel
# All 802.11 frames tunnelled from AP to WLC for processing

# Autonomous AP (no WLC) — configured directly:
AP# configure terminal
AP(config)# interface dot11radio 0            ! 2.4 GHz radio
AP(config-if)# ssid CORPORATE
AP(config-if-ssid)# vlan 10
AP(config-if-ssid)# authentication open
AP(config-if-ssid)# authentication key-management wpa version 2
AP(config-if-ssid)# wpa-psk ascii CorpWifi!2024
AP(config-if-ssid)# exit
AP(config-if)# no shutdown
AP(config-if)# exit

# WLC SSID concepts (GUI-based, but know the terms):
# - WLAN profile: SSID name + security policy
# - Interface: maps SSID to a VLAN on the wired side
# - RF profile: channel, power settings per AP group
# - FlexConnect: APs can locally switch traffic if WLC link fails

# Verify on a lightweight AP (connected to WLC):
AP# show capwap client rcb                    ! CAPWAP session detail
AP# show dot11 associations                   ! connected clients
```

---

## Gap 4 — GNS3 Lab Scenarios (Hands-On Practice)
**Missing from:** All four files (they cover commands but no end-to-end lab walk-throughs)

These are the exact topologies to build in GNS3 to practice everything in the lab folder.

### Lab 1 — Basic L2/L3 — From Zero to Routing

```
Topology:
PC1 (VLAN 10) ─── SW1 ─── trunk ─── R1 ─── internet
PC2 (VLAN 20) ───/          └─── SW2 ─── PC3 (VLAN 30)

Steps:
1. SW1: hostname, SSH, management SVI IP, default-gateway
2. SW1: vlan 10, 20, 30 — assign access ports
3. SW1 ↔ R1: configure trunk
4. R1: router-on-a-stick subinterfaces for VLAN 10/20/30
5. R1: DHCP pools for each VLAN
6. Test: PC1 pings PC2 (inter-VLAN), PC1 pings PC3

Verify at each step:
  SW1# show vlan brief
  SW1# show interfaces trunk
  R1#  show ip interface brief
  R1#  show ip dhcp binding
  PC1> ping 10.20.20.x
```

### Lab 2 — OSPF Multi-Area + Redistribution

```
Topology:
R1 (Area 0 ABR) ─── R2 (Area 0) ─── R3 (Area 10)
                                └─── R4 (Area 20 — stub)

Steps:
1. Configure OSPFv2 on all routers
2. R1: area 10 range (summarise into Area 0)
3. R4: area 20 stub
4. Inject a static route via default-information originate on R2
5. Verify full reachability, check summarised routes, check stub area

Verify:
  R3# show ip route ospf
  R4# show ip route               ! should only have summary + default
  R1# show ip ospf database summary
```

### Lab 3 — ASA Firewall with DMZ

```
Topology:
Internet ─── ASA (outside/dmz/inside) ─── SW1 ─── hosts
                        └── DMZ ─── WebServer

Steps:
1. ASA: configure inside (100), outside (0), dmz (50)
2. ASA: PAT for inside → Internet
3. ASA: Static NAT for DMZ web server
4. ASA: ACL on outside — allow TCP 80/443 to DMZ server only
5. Test: inside host browses Internet, external host reaches web server

Verify:
  FW1# show xlate
  FW1# show conn
  FW1# show access-list OUTSIDE_IN
  FW1# packet-tracer input outside tcp 1.1.1.1 1024 203.0.113.5 443
```

### Lab 4 — IPsec VPN Site-to-Site

```
Topology:
Site-A (10.10.0.0/16) ─── R1 ─── Internet ─── R2 ─── Site-B (10.20.0.0/16)

Steps:
1. R1 & R2: configure WAN IPs, default routes
2. R1 & R2: IKEv2 proposal, policy, keyring, profile
3. R1 & R2: transform set, IPsec profile
4. R1 & R2: GRE tunnel with IPsec protection
5. Add static routes: Site-A network via tunnel to Site-B

Verify:
  R1# show crypto ikev2 sa        ! should show 1 IKEv2 SA
  R1# show crypto ipsec sa        ! encaps/decaps count should increment with pings
  R1# show interfaces tunnel 0    ! line protocol up
  R1# ping 10.20.20.1 source 10.10.10.1
```

### Lab 5 — Full Security Lab (Complete-cyber scenarios)

```
Build on Lab 1 topology, add:
1. DHCP snooping on SW1 (untrust all access ports, trust uplink)
2. Dynamic ARP inspection on VLANs 10/20/30
3. Port security on all access ports (maximum 1, sticky, shutdown)
4. BPDU Guard on all PortFast ports
5. uRPF on R1 WAN interface
6. CoPP policy on R1 (rate-limit ICMP, SSH, routing protocols)
7. SNMPv3 on all devices (delete public/private communities)
8. NTP authentication (R1 as NTP server, all switches sync to R1)
9. AAA with local fallback on all devices (TACACS+ in production)

Verify each security control is active using the show commands from complete-cyber.md
```

---

## Gap 5 — Subnetting Quick Reference
**Missing from:** All four files

Understanding subnetting is prerequisite for all the IP configuration in the lab. No subnetting reference exists in any file.

### IPv4 Subnet Mask Cheat Sheet

| CIDR | Mask | Hosts | Increment |
|---|---|---|---|
| /24 | 255.255.255.0 | 254 | 256 |
| /25 | 255.255.255.128 | 126 | 128 |
| /26 | 255.255.255.192 | 62 | 64 |
| /27 | 255.255.255.224 | 30 | 32 |
| /28 | 255.255.255.240 | 14 | 16 |
| /29 | 255.255.255.248 | 6 | 8 |
| /30 | 255.255.255.252 | 2 | 4 — point-to-point links |
| /31 | 255.255.255.254 | 2 (no broadcast) | 2 — RFC 3021 p2p |
| /32 | 255.255.255.255 | 1 host — loopback, null routes | 1 |
| /23 | 255.255.254.0 | 510 | 512 |
| /22 | 255.255.252.0 | 1022 | 1024 |
| /21 | 255.255.248.0 | 2046 | 2048 |
| /20 | 255.255.240.0 | 4094 | 4096 |
| /16 | 255.255.0.0 | 65534 | 65536 |

### Subnetting Formula
```
Number of subnets   = 2^(bits borrowed)
Hosts per subnet    = 2^(host bits) - 2
Subnet increment    = 256 - last-octet mask value

Example: 192.168.10.0/27
Mask = 255.255.255.224
Last octet: 256 - 224 = 32 (increment)
Subnets: .0, .32, .64, .96, .128, .160, .192, .224
Hosts per subnet: 2^5 - 2 = 30
```

### IPv6 Subnetting

```
# IPv6 uses /64 for every LAN segment (the last 64 bits = host portion)
# Subnet by changing bits 48-63 (the subnet bits in a /48 allocation)

# Example: ISP gives you 2001:db8:1::/48
# You can create 2^16 = 65536 /64 subnets:
# 2001:db8:1:0000::/64  → Subnet 0
# 2001:db8:1:0001::/64  → Subnet 1
# 2001:db8:1:FFFF::/64  → Subnet 65535
```

---

## Gap 6 — RIP and RIPng (Basic Routing Protocol — CCNA Exam)
**OSI: L3 (Network)**
**Missing from:** All four files

RIP appears on the CCNA exam as background knowledge and comparison material.

```
# ==================== RIPv2 ====================
R1(config)# router rip
R1(config-router)# version 2                           ! RIPv1 is classful and broken — always use v2
R1(config-router)# no auto-summary                     ! disable classful summarisation
R1(config-router)# network 10.0.0.0                    ! classful network statement (no mask)
R1(config-router)# network 192.168.1.0
R1(config-router)# passive-interface gigabitethernet 0/0  ! no updates on this interface
R1(config-router)# default-information originate       ! inject default route
R1(config-router)# exit

# RIPv2 uses UDP port 520, multicast 224.0.0.9
# Maximum hop count: 15 (16 = unreachable)
# Admin Distance: 120 (worse than OSPF 110, EIGRP 90, static 1)
# Convergence: slow (periodic 30s updates)

# Verify
R1# show ip rip database                               ! RIP routing database
R1# show ip route rip                                  ! routes from RIP (marked R)
R1# debug ip rip                                       ! packet-level trace

# ==================== RIPng (RIP for IPv6) ====================
R1(config)# ipv6 router rip RIP_V6                     ! process name required for RIPng
R1(config-rtr)# exit

R1(config)# interface gigabitethernet 0/0
R1(config-if)# ipv6 rip RIP_V6 enable                 ! enable per-interface (like OSPFv3/EIGRPv6)
R1(config-if)# exit

# Verify
R1# show ipv6 rip                                      ! RIPng process
R1# show ipv6 route rip
```

---

## Gap 7 — Wireless Security Deep Dive
**OSI: L1–L7**
**Missing from:** `complete-cyber.md` (covers wired security only)

The existing security file is thorough for wired, but wireless attacks and defenses are absent.

```
# WPA2-Enterprise requires 802.1X + RADIUS — here is the full chain:
# 1. Client (Supplicant) → AP → WLC → RADIUS server (ISE)
# 2. RADIUS validates identity (certificate or username/password via EAP)
# 3. RADIUS sends dynamic VLAN ID back to WLC
# 4. WLC instructs AP to put that client in the correct VLAN

# Key EAP methods for WPA2/WPA3-Enterprise:
# EAP-TLS  : Both client and server use certificates — strongest
# PEAP      : Only server uses certificate, client uses password — most common
# EAP-TTLS : Like PEAP but tunnels legacy auth methods

# Management Frame Protection (802.11w) — stops de-auth attacks
# Configured on the SSID/WLAN profile in WLC:
# Protected Management Frames: Required (blocks all MFP attacks)
# Optional (most compatible) vs Required (most secure — rejects non-MFP clients)

# Rogue AP detection:
# WLC classifies nearby APs as: Managed / Rogue / Friendly / Malicious
# A rogue AP on the same wired network is detected via its MAC address in the ARP table
# A rogue AP not on wired network is detected via RF scanning by managed APs
```

### Wireless Threat Matrix

| Threat | Attack | Layer | Mitigation |
|---|---|---|---|
| Fake AP | Evil twin | L1–L2 | WPA2-Enterprise (server cert validates network) |
| Kick clients off | De-authentication attack | L2 | 802.11w (MFP) |
| Brute force | WPS PIN attack | L7 | Disable WPS |
| Offline crack | WPA2-PSK dictionary attack | L6 | WPA3-SAE, strong PSK |
| Credential theft | Captive portal phishing | L7 | 802.1X + cert-based EAP |
| Eavesdrop | Monitor mode sniffing | L1–L2 | WPA2/WPA3 — encrypt everything |
| Rogue DHCP via AP | Rogue AP with DHCP | L7 | DHCP snooping on the uplink VLAN |

---

## Gap 8 — CCNA Exam Topics Quick Reference
**Missing from:** All four files

None of the files mention exam structure, weight, or what to prioritise.

### CCNA 200-301 Exam Domain Weights

| Domain | Weight |
|---|---|
| Network Fundamentals | 20% |
| Network Access (VLANs, STP, EtherChannel, Wireless) | 20% |
| IP Connectivity (Routing, OSPF) | 25% |
| IP Services (NAT, DHCP, NTP, SNMP, QoS) | 10% |
| Security Fundamentals | 15% |
| Automation and Programmability | 10% |

### Topics in this Lab vs. Exam Domains

| Exam Domain | Covered in lab? | File |
|---|---|---|
| OSI model | ✅ Full | `cli-noted.md`, all files |
| Ethernet switching (VLANs, STP, trunk) | ✅ Full | `day4-cli.md` |
| Wireless basics | ⚠️ Partial | This file (Gap 3) |
| IPv4 addressing & subnetting | ⚠️ No subnetting reference | This file (Gap 5) |
| IPv6 | ⚠️ Minimal | This file (Gap 1) |
| Static & OSPF routing | ✅ Full | `day4-cli.md`, `advance-cisco.md` |
| NAT/PAT | ✅ Full | `day4-cli.md` |
| ACLs (standard + extended) | ✅ Full | `day4-cli.md`, `complete-cyber.md` |
| DHCP | ✅ Full | `day4-cli.md` |
| NTP, SNMP, Syslog | ✅ Full | `day4-cli.md`, `advance-cisco.md` |
| QoS concepts | ✅ Full | `advance-cisco.md` |
| Security (port security, DAI, DHCP snooping) | ✅ Full | `day4-cli.md`, `complete-cyber.md` |
| AAA, 802.1X | ✅ Full | `advance-cisco.md`, `complete-cyber.md` |
| VPN concepts | ✅ Full | `advance-cisco.md`, `complete-cyber.md` |
| Automation (NETCONF, RESTCONF, Ansible) | ⚠️ Concepts only | `advance-cisco.md` |
| PPP/WAN serial | ❌ Missing | This file (Gap 2) |
| RIP | ❌ Missing | This file (Gap 6) |

---

## Gap 9 — FHRP Comparison (GLBP missing)
**OSI: L3**
**Missing from:** `advance-cisco.md` only covers HSRP and VRRP

**GLBP (Gateway Load Balancing Protocol)** is Cisco proprietary like HSRP but actively load-balances across multiple routers — all routers forward traffic simultaneously.

```
# GLBP — one virtual IP, multiple virtual MACs (each router gets its own vMAC)
R1(config)# interface gigabitethernet 0/0
R1(config-if)# ip address 10.10.10.2 255.255.255.0
R1(config-if)# glbp 1 ip 10.10.10.1              ! virtual IP shared by all group members
R1(config-if)# glbp 1 priority 150               ! AVG (Active Virtual Gateway) election
R1(config-if)# glbp 1 preempt
R1(config-if)# glbp 1 load-balancing round-robin  ! round-robin | weighted | host-dependent
R1(config-if)# exit

R2(config)# interface gigabitethernet 0/0
R2(config-if)# ip address 10.10.10.3 255.255.255.0
R2(config-if)# glbp 1 ip 10.10.10.1
R2(config-if)# glbp 1 priority 100
R2(config-if)# glbp 1 preempt
R2(config-if)# exit

# AVG (Active Virtual Gateway) = elected router that answers ARP for the VIP
# AVF (Active Virtual Forwarder) = each router forwards traffic for its own vMAC
# Hosts see one VIP but get different vMACs → true load balancing

# Verify
R1# show glbp                               ! group, AVG, AVF roles, vMACs
R1# show glbp brief                         ! one-line summary
```

### FHRP Comparison Table

| Property | HSRP | VRRP | GLBP |
|---|---|---|---|
| Standard | Cisco proprietary | Open (RFC 5798) | Cisco proprietary |
| Active routers | 1 | 1 | Multiple |
| Load balancing | No (only via multiple groups) | No | Yes (built-in) |
| Virtual MAC | 0000.0c9f.f0xx | 0000.5e00.01xx | 0007.b4xx.xxyy |
| Preempt default | Disabled | Enabled | Disabled |
| Election | Priority → highest IP | Priority → highest IP | Priority → highest IP |
| OSI layer | L3 (virtual IP) | L3 | L3 |

---

## Gap 10 — Cisco IOS Image Management & Password Recovery
**Missing from:** All four files

This is practical knowledge every network engineer needs on day one.

```
# ==================== IOS Image Management ====================

# Check current IOS version and flash contents
R1# show version                            ! IOS version, uptime, flash size, RAM
R1# show flash:                             ! files in flash memory
R1# dir flash:                              ! same — with sizes and dates

# Copy IOS image from TFTP server to flash
R1# copy tftp: flash:
  Address or name of remote host? 192.168.1.100
  Source filename? c2900-universalk9-mz.SPA.157-3.M6.bin
  Destination filename? c2900-universalk9-mz.SPA.157-3.M6.bin

# Verify MD5 checksum after copy (ensure no corruption)
R1# verify /md5 flash:c2900-universalk9-mz.SPA.157-3.M6.bin

# Set boot system order (define which image to boot)
R1(config)# boot system flash:c2900-universalk9-mz.SPA.157-3.M6.bin
R1(config)# boot system tftp:c2900-universalk9-mz.SPA.157-3.M6.bin 192.168.1.100  ! fallback
R1(config)# boot system rom                ! ROMMON as final fallback

# Check boot config
R1# show boot                              ! current boot path order

# Delete old image (after confirming new one boots successfully)
R1# delete flash:old-image.bin

# ==================== Password Recovery Procedure ====================
# Use when you forgot the enable secret and cannot log in.
# Physical console access to the device is REQUIRED.

Step 1: Power cycle the router
Step 2: Press Ctrl+Break within 60 seconds to enter ROMMON

# In ROMMON:
rommon 1> confreg 0x2142       ! tell IOS to skip startup-config on next boot (config register)
rommon 2> reset                 ! reboot

# IOS boots without loading startup-config (no passwords)
# Enter User EXEC → Enable → Global Config

Router> enable                  ! no password required now
Router# copy startup-config running-config   ! load the old config (now we can see it)
Router(config)# enable secret NEW_PASSWORD   ! set a new password
Router(config)# config-register 0x2102       ! restore normal boot (read startup-config)
Router(config)# exit
Router# write memory                         ! save the new password to startup-config

# Config register values:
# 0x2102 = normal boot (read NVRAM config) ← default
# 0x2142 = boot without reading NVRAM config ← password recovery
# 0x2100 = always boot to ROMMON

# Verify after recovery:
R1# show version | include Configuration register
```

---

## Gap 11 — Loopback Interfaces & Their Purpose
**Missing from:** All four files (loopbacks used in examples but never explained)

```
# A loopback interface is a virtual interface that is ALWAYS up — it has no physical cable.
# It never goes down unless you administratively shut it.

# Why use loopbacks:
# 1. Stable router ID for OSPF, EIGRP, BGP (doesn't change if physical interface fails)
# 2. Source interface for management traffic (SSH, SNMP, Syslog, NTP) — always reachable
# 3. VPN tunnel source — survives a physical link failover
# 4. Null routing (attract traffic to null0 for blackholing)

R1(config)# interface loopback 0
R1(config-if)# ip address 1.1.1.1 255.255.255.255     ! /32 — no subnet, just a host address
R1(config-if)# description MGMT_AND_ROUTER_ID
R1(config-if)# exit

# Using loopback as OSPF router-id
R1(config)# router ospf 1
R1(config-router)# router-id 1.1.1.1                  ! matches loopback IP — stable

# Using loopback as SSH source
R1(config)# ip ssh source-interface loopback0

# Using loopback as syslog source
R1(config)# logging source-interface loopback0

# Advertise the loopback into OSPF (so others can reach it)
R1(config)# router ospf 1
R1(config-router)# network 1.1.1.1 0.0.0.0 area 0     ! /32 wildcard = exact host

# Verify
R1# show interfaces loopback 0                          ! always shows "up/up"
R1# show ip interface brief | include Loopback
```

---

## Gap 12 — IOS Troubleshooting Tools Not Covered
**Missing from:** All four files have `show` commands but miss these advanced diagnostic tools.

```
# ==================== TCL ping script (test many hosts at once) ====================
R1# tclsh
Router(tcl)# foreach addr {
+ 10.10.10.1
+ 10.20.20.1
+ 10.30.30.1
+ 192.168.1.1
+ } { ping $addr }

# ==================== IP SLA with Jitter probe (VoIP quality) ====================
# Covered in advance-cisco.md but the MOS score interpretation is missing:
# MOS (Mean Opinion Score) — VoIP quality metric:
# 5.0 = Excellent (like a local call)
# 4.0 = Good      (most users satisfied)
# 3.5 = Fair       (some users dissatisfied)
# 3.0 = Poor       (significant degradation)
# <2.5 = Unusable

R1# show ip sla statistics 2 details    ! includes MOS score, jitter (ms), packet loss (%)

# ==================== show tech-support (Cisco TAC bundle) ====================
R1# show tech-support            ! dumps ALL show commands to screen — save to file for TAC
R1# show tech-support | redirect flash:/tech-support.txt

# ==================== Conditional debugging (safe in production) ====================
# Without a condition, debug ip packet prints every single packet — kills the router
R1(config)# access-list 199 permit ip host 10.10.10.5 any
R1(config)# access-list 199 permit ip any host 10.10.10.5
R1# debug ip packet 199 detail           ! ONLY debug traffic matching ACL 199

# ==================== show platform (hardware-level forwarding) ====================
R1# show platform cef                   ! CEF hardware forwarding table
R1# show platform resources             ! CPU and memory utilisation

# ==================== Memory and CPU diagnostics ====================
R1# show processes cpu sorted           ! top processes by CPU usage
R1# show processes cpu history          ! CPU % over time (5s / 1m / 5m)
R1# show processes memory sorted        ! top processes by memory usage
R1# show memory statistics              ! total/used/free memory breakdown

# ==================== Interface error analysis ====================
R1# show interfaces fastethernet 0/1 counters errors   ! detailed per-counter error stats
R1# show interfaces fastethernet 0/1 counters           ! full Tx/Rx counters
R1# clear counters fastethernet 0/1    ! reset counters (do before testing a fix)

# ==================== CDP as a troubleshooting tool ====================
# CDP tells you exactly what is connected to each port without tracing cables
R1# show cdp neighbors detail          ! remote device: hostname, IP, platform, IOS version, interface
# A device not showing in CDP = L1 or L2 problem on that link
```

---

## Gap 13 — Interface Range and Template Commands
**Missing from:** All four files

```
# ==================== interface range — apply config to many ports at once ====================
SW1(config)# interface range fastethernet 0/1 - 12
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 10
SW1(config-if-range)# spanning-tree portfast
SW1(config-if-range)# spanning-tree bpduguard enable
SW1(config-if-range)# switchport port-security
SW1(config-if-range)# switchport port-security maximum 1
SW1(config-if-range)# switchport port-security mac-address sticky
SW1(config-if-range)# switchport port-security violation shutdown
SW1(config-if-range)# no cdp enable
SW1(config-if-range)# no shutdown
SW1(config-if-range)# exit

# Multiple non-contiguous ranges:
SW1(config)# interface range fastethernet 0/1 - 6, fastethernet 0/9 - 12, gigabitethernet 0/1

# ==================== Default interface (reset to factory) ====================
SW1(config)# default interface fastethernet 0/5     ! wipe all config from this interface

# ==================== Interface description (documentation) ====================
R1(config)# interface gigabitethernet 0/0
R1(config-if)# description UPLINK-to-CORE-SW1-Gi0/24-VLAN10-20-30
R1(config-if)# exit

# Verify all descriptions at once
R1# show interfaces description         ! all interfaces with their descriptions and state
```

---

## Full Gap Summary Table

| Gap | Topic | Priority | Exam? |
|---|---|---|---|
| 1 | IPv6 addressing, OSPFv3, DHCPv6, ACLs, RA Guard | **High** | Yes — CCNA 200-301 |
| 2 | PPP, HDLC, CHAP, serial interfaces | **Medium** | Yes — CCNA 200-301 |
| 3 | Wireless 802.11, WPA2/WPA3, WLC, CAPWAP | **High** | Yes — CCNA 200-301 (20%) |
| 4 | GNS3 lab scenarios end-to-end | **High** | Practice only |
| 5 | Subnetting reference (IPv4 + IPv6) | **High** | Yes — frequently tested |
| 6 | RIPv2 and RIPng | **Low** | Yes — comparison questions |
| 7 | Wireless security (evil twin, de-auth, WPA3-SAE) | **Medium** | Yes — Security domain |
| 8 | CCNA exam domain weights and study map | **High** | Meta — exam strategy |
| 9 | GLBP, full FHRP comparison | **Low** | Mentioned on exam |
| 10 | IOS image management, password recovery | **High** | Practical lab skill |
| 11 | Loopback interface purpose and best practices | **Medium** | Referenced everywhere |
| 12 | Advanced troubleshooting tools (TCL, MOS, tech-support) | **Medium** | Practical |
| 13 | Interface range, default interface, descriptions | **Low** | Practical lab efficiency |

---

> **Study order recommendation:**
> Fix Gap 5 (subnetting) first — you cannot do any IP work without it.
> Then Gap 1 (IPv6) + Gap 3 (Wireless) — highest exam weight for topics not yet covered.
> Then Gap 2 (PPP/WAN) + Gap 10 (image management) — practical skills for GNS3 labs.
> Then Gap 4 (lab scenarios) — practice all existing files inside GNS3.
> The remaining gaps fill in edge cases and depth.
