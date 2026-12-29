# Advanced Cisco CLI Reference — Beyond CCNA Firewall Basics

> **Prerequisite:** This document assumes you are comfortable with everything in `day4-cli.md` —  
> VLANs, trunking, OSPF, NAT, ACLs, ASA setup, and Zone-Based Firewall.  
> The topics here map to **CCNP Enterprise / Security** and professional deployment scenarios.

---

## Table of Contents

| # | Topic | OSI Layer(s) |
|---|---|---|
| 1 | HSRP / VRRP — First Hop Redundancy | L3 |
| 2 | EIGRP — Advanced Distance-Vector Routing | L3 |
| 3 | BGP — Border Gateway Protocol (Internet routing) | L3 |
| 4 | OSPF Multi-Area & Route Summarisation | L3 |
| 5 | Redistribution Between Routing Protocols | L3 |
| 6 | Route Maps & Policy-Based Routing (PBR) | L3–L4 |
| 7 | QoS — Quality of Service (DSCP, shaping, policing) | L2–L4 |
| 8 | MPLS — Multiprotocol Label Switching | L2.5 |
| 9 | GRE & IPsec Site-to-Site VPN | L3–L6 |
| 10 | DMVPN — Dynamic Multipoint VPN | L3 |
| 11 | 802.1X — Port-Based Network Access Control | L2 |
| 12 | RADIUS & TACACS+ — AAA | L7 |
| 13 | ASA High Availability (Active/Standby Failover) | L3–L7 |
| 14 | ASA Threat Detection & Botnet Filter | L7 |
| 15 | ASA VPN — Remote-Access SSL/IKEv2 | L3–L7 |
| 16 | Cisco IOS IPS (Intrusion Prevention) | L3–L7 |
| 17 | NetFlow — Traffic Telemetry | L3–L4 |
| 18 | SNMP — Network Monitoring | L7 |
| 19 | IP SLA — Proactive Path Monitoring | L3–L7 |
| 20 | SDN / Cisco DNA Centre Concepts | All layers |

---

## 1. HSRP / VRRP — First Hop Redundancy Protocol
**OSI: L3 (Network)**

When a default gateway router fails, end-hosts have no way to reach other networks. HSRP (Cisco proprietary) and VRRP (open standard, RFC 5798) solve this by grouping two or more routers behind a single **virtual IP** (VIP). Hosts point their default gateway at the VIP; one router is Active, the other Standby. If the Active router fails, the Standby takes over in seconds — transparent to the hosts.

```
# --- HSRP on R1 (Active router for group 10) ---
R1(config)# interface gigabitethernet 0/0
R1(config-if)# ip address 10.10.10.2 255.255.255.0
R1(config-if)# standby version 2                       ! use HSRPv2 (supports IPv6)
R1(config-if)# standby 10 ip 10.10.10.1               ! group 10, virtual IP = gateway hosts use
R1(config-if)# standby 10 priority 110                 ! higher priority = preferred Active (default 100)
R1(config-if)# standby 10 preempt                      ! reclaim Active role when it recovers
R1(config-if)# standby 10 timers 1 3                   ! hello every 1s, dead after 3s (fast failover)
R1(config-if)# standby 10 track gigabitethernet 0/1 20 ! decrement priority by 20 if uplink fails
R1(config-if)# exit

# --- HSRP on R2 (Standby router for group 10) ---
R2(config)# interface gigabitethernet 0/0
R2(config-if)# ip address 10.10.10.3 255.255.255.0
R2(config-if)# standby version 2
R2(config-if)# standby 10 ip 10.10.10.1
R2(config-if)# standby 10 priority 90                  ! lower = Standby
R2(config-if)# standby 10 preempt
R2(config-if)# exit

# Verify
R1# show standby                        ! group, role (Active/Standby), VIP, priority
R1# show standby brief                  ! one-line summary per interface/group

# --- VRRP (open standard — same concept, different syntax) ---
R1(config)# interface gigabitethernet 0/0
R1(config-if)# vrrp 10 ip 10.10.10.1
R1(config-if)# vrrp 10 priority 110
R1(config-if)# vrrp 10 preempt
R1(config-if)# exit

R1# show vrrp brief
```

**OSI connection:** The virtual MAC address `0000.0c9f.f00a` (HSRPv2) or `0000.5e00.0101` (VRRP) is a L2 construct. The virtual IP is a L3 construct. The election and heartbeat are L3 multicast packets (224.0.0.102 for HSRPv2, 224.0.0.18 for VRRP).

---

## 2. EIGRP — Enhanced Interior Gateway Routing Protocol
**OSI: L3 (Network)**

EIGRP is Cisco's advanced distance-vector routing protocol. It converges faster than OSPF in many topologies because it maintains a **Feasibility Condition** backup route (the Feasible Successor) in the DUAL table — if the primary route fails, the backup installs instantly with zero recalculation.

```
# Enable EIGRP autonomous system 100 on R1
R1(config)# router eigrp 100

# Advertise networks (use exact subnet; wildcard mask)
R1(config-router)# network 10.10.10.0 0.0.0.255
R1(config-router)# network 10.20.20.0 0.0.0.255
R1(config-router)# network 192.168.1.0 0.0.0.255

# Disable auto-summary (critical — prevents classful route aggregation bugs)
R1(config-router)# no auto-summary

# Router ID (best practice — prevents ID change on reboot)
R1(config-router)# eigrp router-id 1.1.1.1

# Passive interface — stop sending EIGRP hellos to access ports
R1(config-router)# passive-interface gigabitethernet 0/0.10
R1(config-router)# exit

# Tune timers (hello / hold)
R1(config)# interface gigabitethernet 0/1
R1(config-if)# ip hello-interval eigrp 100 5    ! send hello every 5s (default 5)
R1(config-if)# ip hold-time eigrp 100 15        ! declare neighbour dead after 15s (default 15)
R1(config-if)# exit

# Bandwidth / delay tuning (affects metric calculation — do NOT set actual bandwidth)
R1(config)# interface serial 0/0/0
R1(config-if)# bandwidth 1024                   ! in Kbps — used by EIGRP metric formula
R1(config-if)# delay 100                        ! in tens of microseconds

# Verify
R1# show ip eigrp neighbors               ! neighbour table — AS, hold timer, uptime
R1# show ip eigrp topology               ! DUAL table: Successor + Feasible Successor routes
R1# show ip eigrp topology all-links     ! all routes including those failing feasibility condition
R1# show ip route eigrp                  ! routes installed from EIGRP (marked D)
R1# show ip eigrp interfaces             ! which interfaces are running EIGRP
```

**Key EIGRP metric components:**
- **Bandwidth** (of the slowest link on the path)
- **Delay** (sum of delays along the path)
- By default: `metric = [K1×BW + K3×Delay] × 256` where BW = 10^7 / bandwidth_Kbps

---

## 3. BGP — Border Gateway Protocol
**OSI: L3 (Network)**

BGP is the routing protocol of the Internet. Inside a company it runs as **iBGP** (same AS); between ISPs/organisations it runs as **eBGP** (different AS). BGP uses TCP port 179 — it is a session-based L7 protocol that installs L3 routes.

```
# --- eBGP: peering with ISP (AS 65001 ↔ ISP AS 100) ---
R1(config)# router bgp 65001                   ! your autonomous system number

# Declare eBGP neighbour (ISP router directly connected)
R1(config-router)# neighbor 203.0.113.2 remote-as 100
R1(config-router)# neighbor 203.0.113.2 description ISP-UPSTREAM

# Advertise your public IP block to the Internet
R1(config-router)# network 198.51.100.0 mask 255.255.255.0

# Default route from ISP (if ISP is sending you a full table, also add this)
R1(config-router)# neighbor 203.0.113.2 default-originate

# --- iBGP: peering between two routers in the same AS ---
R1(config)# router bgp 65001
R1(config-router)# neighbor 10.0.0.2 remote-as 65001         ! same AS = iBGP
R1(config-router)# neighbor 10.0.0.2 update-source loopback0 ! use stable loopback IP as source
R1(config-router)# neighbor 10.0.0.2 next-hop-self           ! rewrite next-hop for iBGP peers

# BGP attributes — used to influence path selection
# Local preference (iBGP only — higher is preferred; affects outbound traffic)
R1(config)# route-map SET_LOCALPREF permit 10
R1(config-route-map)# set local-preference 200
R1(config-route-map)# exit
R1(config)# router bgp 65001
R1(config-router)# neighbor 203.0.113.2 route-map SET_LOCALPREF in

# AS-path prepending (makes your AS look farther away — used to influence inbound traffic)
R1(config)# route-map PREPEND_PATH permit 10
R1(config-route-map)# set as-path prepend 65001 65001 65001   ! prepend own AS 3 times
R1(config-route-map)# exit

# Verify
R1# show bgp summary                   ! neighbour table: state, prefixes received
R1# show bgp neighbors 203.0.113.2     ! full session detail, timers, capabilities
R1# show ip bgp                        ! full BGP table: best path marked with >
R1# show ip bgp 198.51.100.0/24        ! path detail for a specific prefix
R1# show ip route bgp                  ! routes installed in RIB from BGP (marked B)
```

**BGP path selection order (know this for exams and production):**
1. Highest **Weight** (Cisco-local, not advertised)
2. Highest **Local Preference** (iBGP scope)
3. Locally originated
4. Shortest **AS-path**
5. Lowest **Origin** (i < e < ?)
6. Lowest **MED** (from neighbour AS)
7. eBGP over iBGP
8. Lowest IGP metric to next-hop
9. Lowest router-id

---

## 4. OSPF Multi-Area & Route Summarisation
**OSI: L3 (Network)**

Single-area OSPF is in `day4-cli.md`. As the network grows, all routers hold the full link-state database (LSDB). Multi-area OSPF solves this: Area 0 (backbone) connects to stub areas, limiting LSDB size. **ABRs** (Area Border Routers) sit between areas and summarise routes.

```
# R1 is an ABR between Area 0 (backbone) and Area 10
R1(config)# router ospf 1
R1(config-router)# router-id 1.1.1.1

# Interfaces in Area 0 (backbone)
R1(config-router)# network 10.0.0.0 0.0.0.255 area 0

# Interfaces in Area 10
R1(config-router)# network 10.10.10.0 0.0.0.255 area 10
R1(config-router)# network 10.10.20.0 0.0.0.255 area 10

# Summarise Area 10 routes into Area 0 (reduces LSA count in backbone)
R1(config-router)# area 10 range 10.10.0.0 255.255.0.0   ! summarise 10.10.x.x/16 → Area 0

# Stub area — block external (Type 5) LSAs from entering (saves memory on small routers)
R1(config-router)# area 20 stub

# Totally stubby — block external AND inter-area (Type 3/4/5) LSAs; only default route in
R1(config-router)# area 30 stub no-summary

# NSSA (Not-So-Stubby Area) — stub area that can still originate external routes (Type 7)
R1(config-router)# area 40 nssa

# OSPF authentication (MD5) on an interface
R1(config)# interface gigabitethernet 0/1
R1(config-if)# ip ospf authentication message-digest
R1(config-if)# ip ospf message-digest-key 1 md5 ospf_secret
R1(config-if)# exit

# Adjust DR/BDR election — higher priority wins (0 = never become DR)
R1(config)# interface gigabitethernet 0/0
R1(config-if)# ip ospf priority 200
R1(config-if)# exit

# Change OSPF cost manually (lower = preferred path)
R1(config)# interface gigabitethernet 0/0
R1(config-if)# ip ospf cost 10
R1(config-if)# exit

# Verify
R1# show ip ospf                           ! process, router-id, area list, SPF statistics
R1# show ip ospf database                  ! full LSDB — Router, Network, Summary LSAs
R1# show ip ospf database summary          ! Type 3 LSAs (inter-area summaries)
R1# show ip ospf border-routers            ! ABR and ASBR entries
R1# show ip ospf interface gigabitethernet 0/0  ! cost, priority, DR/BDR, timers
```

---

## 5. Redistribution Between Routing Protocols
**OSI: L3 (Network)**

When two different routing protocols run on the same router (e.g., OSPF and EIGRP meeting at a boundary), redistribution imports routes from one protocol into the other. Without it, each protocol is blind to the other's networks.

```
# Redistribute EIGRP routes into OSPF (R1 is the boundary router)
R1(config)# router ospf 1
R1(config-router)# redistribute eigrp 100 subnets metric 20 metric-type E2
# subnets   — include classless (non-classful) routes
# metric 20 — OSPF external metric assigned to redistributed routes
# E2        — external type 2 (metric doesn't increase hop-to-hop; most common)
R1(config-router)# exit

# Redistribute OSPF routes into EIGRP
R1(config)# router eigrp 100
R1(config-router)# redistribute ospf 1 metric 10000 100 255 1 1500
# metric values: bandwidth(Kbps) delay(10µs) reliability load MTU
R1(config-router)# exit

# Redistribute static routes into OSPF (e.g., inject a default route)
R1(config)# ip route 0.0.0.0 0.0.0.0 203.0.113.2            ! static default to ISP
R1(config)# router ospf 1
R1(config-router)# default-information originate always      ! inject as Type 5 LSA
R1(config-router)# exit

# Use a route-map to filter what gets redistributed (best practice)
R1(config)# access-list 50 permit 10.10.0.0 0.0.255.255      ! only redistribute 10.10.x.x
R1(config)# route-map FILTER_REDIST permit 10
R1(config-route-map)# match ip address 50
R1(config-route-map)# exit
R1(config)# router ospf 1
R1(config-router)# redistribute eigrp 100 subnets route-map FILTER_REDIST
R1(config-router)# exit

# Verify
R1# show ip route                           ! redistributed routes appear as external (O E2, D EX)
R1# show ip ospf database external          ! Type 5 external LSAs
```

---

## 6. Route Maps & Policy-Based Routing (PBR)
**OSI: L3–L4 (Network + Transport)**

A **route map** is a multi-line conditional construct — match criteria, then set actions — used in redistribution, BGP, PBR, and NAT. **Policy-Based Routing** overrides the normal routing table: you can send specific traffic (by source IP, ACL, packet length) to a different next-hop than the routing table would choose.

```
# --- Route Map: set next-hop based on source IP (PBR) ---
# Traffic from 10.10.10.0/24 goes via ISP1 (203.0.113.1)
# Traffic from 10.20.20.0/24 goes via ISP2 (203.0.114.1)

R1(config)# access-list 101 permit ip 10.10.10.0 0.0.0.255 any
R1(config)# access-list 102 permit ip 10.20.20.0 0.0.0.255 any

R1(config)# route-map PBR_DUAL_ISP permit 10
R1(config-route-map)# match ip address 101
R1(config-route-map)# set ip next-hop 203.0.113.1    ! send VLAN10 traffic out ISP1
R1(config-route-map)# exit

R1(config)# route-map PBR_DUAL_ISP permit 20
R1(config-route-map)# match ip address 102
R1(config-route-map)# set ip next-hop 203.0.114.1    ! send VLAN20 traffic out ISP2
R1(config-route-map)# exit

R1(config)# route-map PBR_DUAL_ISP permit 30         ! everything else: normal routing table
R1(config-route-map)# exit

# Apply PBR to the inbound interface (where traffic arrives from VLANs)
R1(config)# interface gigabitethernet 0/0
R1(config-if)# ip policy route-map PBR_DUAL_ISP
R1(config-if)# exit

# Verify
R1# show route-map PBR_DUAL_ISP                      ! match/set clauses and hit counts
R1# show ip policy                                   ! which interface has which PBR map
R1# debug ip policy                                  ! packet-level trace (use sparingly!)
```

---

## 7. QoS — Quality of Service
**OSI: L2 (CoS), L3 (DSCP/ToS), L4 (port-based classification)**

QoS ensures critical traffic (VoIP, video, management) is not dropped or delayed by bulk traffic. The three-step model: **Classify → Mark → Act** (queue, shape, police).

### DSCP Markings (know these for CCNP)

| Traffic Class | DSCP Value | DSCP Name | Use case |
|---|---|---|---|
| VoIP RTP | 46 | EF (Expedited Forwarding) | Voice payload |
| VoIP Signalling | 26 | AF31 | Call setup (SIP/H.323) |
| Video | 34 | AF41 | Streaming video |
| Critical data | 18 | AF21 | Business apps |
| Best effort | 0 | BE / CS0 | Default internet |

```
# --- MQC (Modular QoS CLI): Classify → Mark → Queue ---

# Step 1: Class maps — identify traffic
R1(config)# class-map match-any CM_VOIP
R1(config-cmap)# match ip dscp ef                   ! already-marked VoIP (L3 DSCP)
R1(config-cmap)# match ip dscp cs3                  ! call signalling
R1(config-cmap)# exit

R1(config)# class-map match-any CM_VIDEO
R1(config-cmap)# match ip dscp af41
R1(config-cmap)# exit

R1(config)# class-map match-all CM_TELNET_BLOCK
R1(config-cmap)# match protocol telnet             ! NBAR L7 protocol recognition
R1(config-cmap)# exit

# Step 2: Policy map — mark and queue
R1(config)# policy-map PM_WAN_EDGE
R1(config-pmap)# class CM_VOIP
R1(config-pmap-c)# priority 512                    ! strict-priority queue — 512 Kbps guaranteed
R1(config-pmap-c)# exit

R1(config-pmap)# class CM_VIDEO
R1(config-pmap-c)# bandwidth percent 30            ! 30% of link bandwidth
R1(config-pmap-c)# exit

R1(config-pmap)# class CM_TELNET_BLOCK
R1(config-pmap-c)# drop                            ! block Telnet entirely
R1(config-pmap-c)# exit

R1(config-pmap)# class class-default
R1(config-pmap-c)# fair-queue                      ! WFQ for remaining traffic
R1(config-pmap-c)# exit
R1(config-pmap)# exit

# Step 3: Apply to outbound interface (where congestion occurs)
R1(config)# interface serial 0/0/0
R1(config-if)# service-policy output PM_WAN_EDGE
R1(config-if)# exit

# Policing (inbound — drop or re-mark traffic that exceeds a rate)
R1(config)# policy-map PM_POLICE_INTERNET
R1(config-pmap)# class class-default
R1(config-pmap-c)# police rate 10000000 bps        ! 10 Mbps hard cap
R1(config-pmap-c)#   conform-action transmit
R1(config-pmap-c)#   exceed-action drop
R1(config-pmap-c)# exit
R1(config-pmap)# exit

R1(config)# interface gigabitethernet 0/1
R1(config-if)# service-policy input PM_POLICE_INTERNET
R1(config-if)# exit

# Verify
R1# show policy-map interface serial 0/0/0         ! queuing stats, drops, matched packets
R1# show class-map                                 ! all defined class maps
R1# show policy-map                                ! all defined policy maps
```

---

## 8. MPLS — Multiprotocol Label Switching
**OSI: L2.5 (between Data Link and Network)**

MPLS inserts a 32-bit label between the L2 header and L3 IP header. Packets are forwarded by **label swapping** (much faster than IP lookup), enabling traffic engineering and VPNs over a service-provider core.

```
# Enable MPLS on interfaces that connect to the MPLS core
R1(config)# ip cef                                   ! Cisco Express Forwarding — required for MPLS
R1(config)# mpls ip                                  ! enable MPLS globally
R1(config)# mpls label protocol ldp                  ! use LDP for label distribution

R1(config)# interface gigabitethernet 0/0
R1(config-if)# mpls ip                               ! enable MPLS on this interface
R1(config-if)# exit

# LDP (Label Distribution Protocol) configuration
R1(config)# mpls ldp router-id loopback0 force       ! stable LDP router-id
R1(config)# mpls ldp graceful-restart                ! survive a process restart without dropping LSPs

# Verify
R1# show mpls interfaces                             ! which interfaces have MPLS enabled
R1# show mpls ldp neighbor                           ! LDP sessions (uses TCP port 646)
R1# show mpls ldp bindings                           ! label bindings for each prefix
R1# show mpls forwarding-table                       ! LFIB — label → outgoing label + interface
R1# show ip cef 10.20.20.0/24                        ! CEF entry for a specific prefix
```

**MPLS VPN (L3VPN) is a service-provider technology** where customer routes are carried in MP-BGP and each customer's traffic is isolated in a separate VRF (Virtual Routing and Forwarding instance):

```
# VRF definition (on PE router) — isolates customer routing tables
R1(config)# ip vrf CUSTOMER_A
R1(config-vrf)# rd 65001:100                         ! route distinguisher — makes routes unique in BGP
R1(config-vrf)# route-target export 65001:100        ! which routes leave this VRF
R1(config-vrf)# route-target import 65001:100        ! which routes enter this VRF
R1(config-vrf)# exit

# Assign customer-facing interface to VRF
R1(config)# interface gigabitethernet 0/2
R1(config-if)# ip vrf forwarding CUSTOMER_A
R1(config-if)# ip address 192.168.100.1 255.255.255.0
R1(config-if)# exit

# Verify per-VRF routing table
R1# show ip route vrf CUSTOMER_A
R1# show ip vrf interfaces
```

---

## 9. GRE & IPsec Site-to-Site VPN
**OSI: GRE = L3 tunnel; IPsec = L3–L6 (encryption)**

**GRE** (Generic Routing Encapsulation) creates a virtual point-to-point tunnel between two routers — it wraps any L3 packet inside another IP packet. By itself GRE is unencrypted. Combining it with **IPsec** gives you a routed, encrypted, authenticated VPN.

```
# --- GRE Tunnel (unencrypted) ---
R1(config)# interface tunnel 0
R1(config-if)# ip address 172.16.100.1 255.255.255.252   ! tunnel endpoint IP
R1(config-if)# tunnel source gigabitethernet 0/1          ! physical WAN interface IP
R1(config-if)# tunnel destination 203.0.114.1             ! remote peer WAN IP
R1(config-if)# tunnel mode gre ip
R1(config-if)# exit

# Route traffic for remote network through the tunnel
R1(config)# ip route 10.20.0.0 255.255.0.0 172.16.100.2  ! remote site via tunnel

# --- IPsec Site-to-Site VPN (IKEv2) ---

# Phase 1: IKEv2 proposal (encryption for the control plane)
R1(config)# crypto ikev2 proposal IKEV2_PROP
R1(config-ikev2-proposal)# encryption aes-cbc-256
R1(config-ikev2-proposal)# integrity sha256
R1(config-ikev2-proposal)# group 14                      ! DH group 14 (2048-bit)
R1(config-ikev2-proposal)# exit

R1(config)# crypto ikev2 policy IKEV2_POL
R1(config-ikev2-policy)# proposal IKEV2_PROP
R1(config-ikev2-policy)# exit

# IKEv2 keyring — pre-shared key for authentication
R1(config)# crypto ikev2 keyring MY_KEYRING
R1(config-ikev2-keyring)# peer REMOTE_SITE
R1(config-ikev2-keyring-peer)# address 203.0.114.1
R1(config-ikev2-keyring-peer)# pre-shared-key vpn_secret_key
R1(config-ikev2-keyring-peer)# exit
R1(config-ikev2-keyring)# exit

# IKEv2 profile
R1(config)# crypto ikev2 profile IKEV2_PROFILE
R1(config-ikev2-profile)# match identity remote address 203.0.114.1 255.255.255.255
R1(config-ikev2-profile)# authentication remote pre-share
R1(config-ikev2-profile)# authentication local pre-share
R1(config-ikev2-profile)# keyring local MY_KEYRING
R1(config-ikev2-profile)# exit

# Phase 2: IPsec transform set (encryption for the data plane)
R1(config)# crypto ipsec transform-set TS_AES256 esp-aes 256 esp-sha256-hmac
R1(cfg-crypto-trans)# mode tunnel
R1(cfg-crypto-trans)# exit

# IPsec profile (bind transform + IKEv2 profile)
R1(config)# crypto ipsec profile IPSEC_PROFILE
R1(ipsec-profile)# set transform-set TS_AES256
R1(ipsec-profile)# set ikev2-profile IKEV2_PROFILE
R1(ipsec-profile)# exit

# Apply IPsec to GRE tunnel
R1(config)# interface tunnel 0
R1(config-if)# tunnel protection ipsec profile IPSEC_PROFILE
R1(config-if)# exit

# Verify
R1# show crypto ikev2 sa                ! IKEv2 phase 1 SA state
R1# show crypto ipsec sa                ! phase 2 SA — esp encryptions, decryptions, errors
R1# show crypto session                 ! summary of all VPN sessions
R1# show interfaces tunnel 0            ! tunnel state, encap/decap counters
```

**OSI connection:** GRE adds a new L3 IP header (outer) around the original L3 packet (inner) — a "packet within a packet." IPsec operates at L3–L6: it encrypts (L6) the payload and adds authentication data at L3.

---

## 10. DMVPN — Dynamic Multipoint VPN
**OSI: L3 (overlay) + L6 (IPsec encryption)**

DMVPN combines GRE, NHRP (Next Hop Resolution Protocol), and IPsec to create a scalable hub-and-spoke VPN where spokes can dynamically build direct spoke-to-spoke tunnels — without pre-configuring every pair.

```
# --- Hub router (HUB) ---
HUB(config)# interface tunnel 0
HUB(config-if)# ip address 10.0.100.1 255.255.255.0
HUB(config-if)# ip nhrp authentication dmvpn123
HUB(config-if)# ip nhrp map multicast dynamic          ! NHRP learns spoke IPs dynamically
HUB(config-if)# ip nhrp network-id 1
HUB(config-if)# tunnel source gigabitethernet 0/1
HUB(config-if)# tunnel mode gre multipoint             ! mGRE — one tunnel serves all spokes
HUB(config-if)# tunnel protection ipsec profile IPSEC_PROFILE
HUB(config-if)# ip ospf 1 area 0                       ! run routing protocol over tunnel
HUB(config-if)# exit

# --- Spoke router (SPOKE1) ---
SPOKE1(config)# interface tunnel 0
SPOKE1(config-if)# ip address 10.0.100.2 255.255.255.0
SPOKE1(config-if)# ip nhrp authentication dmvpn123
SPOKE1(config-if)# ip nhrp nhs 10.0.100.1              ! Hub is the NHRP server
SPOKE1(config-if)# ip nhrp map 10.0.100.1 203.0.113.1  ! static mapping: Hub tunnel IP → Hub WAN IP
SPOKE1(config-if)# ip nhrp map multicast 203.0.113.1
SPOKE1(config-if)# ip nhrp network-id 1
SPOKE1(config-if)# tunnel source gigabitethernet 0/1
SPOKE1(config-if)# tunnel mode gre multipoint
SPOKE1(config-if)# tunnel protection ipsec profile IPSEC_PROFILE
SPOKE1(config-if)# ip ospf 1 area 0
SPOKE1(config-if)# exit

# Verify
HUB# show dmvpn                           ! NHRP entries — which spokes are registered
HUB# show ip nhrp                         ! NHRP mappings (tunnel IP → real WAN IP)
HUB# show crypto session                  ! IPsec sessions from each spoke
```

---

## 11. 802.1X — Port-Based Network Access Control
**OSI: L2 (Data Link) — EAP over LAN (EAPOL)**

802.1X blocks a switch port until the connected device (Supplicant) authenticates to a RADIUS server (Authentication Server) through the switch (Authenticator). This prevents rogue devices from getting network access just by plugging in.

```
# Enable AAA and 802.1X globally
SW1(config)# aaa new-model
SW1(config)# aaa authentication dot1x default group radius   ! use RADIUS for 802.1X auth

# Define the RADIUS server
SW1(config)# radius server CORP_RADIUS
SW1(config-radius-server)# address ipv4 10.10.10.50 auth-port 1812 acct-port 1813
SW1(config-radius-server)# key radius_shared_secret
SW1(config-radius-server)# exit

# Enable 802.1X globally
SW1(config)# dot1x system-auth-control

# Configure an access port for 802.1X
SW1(config)# interface fastethernet 0/5
SW1(config-if)# switchport mode access
SW1(config-if)# dot1x port-control auto           ! auto = port blocked until auth success
# dot1x port-control force-authorized   = always open (bypass auth — for printers, etc.)
# dot1x port-control force-unauthorized = always blocked
SW1(config-if)# dot1x timeout tx-period 10        ! resend EAP request every 10s
SW1(config-if)# authentication host-mode multi-auth  ! allow multiple authenticated devices
SW1(config-if)# authentication fallback GUEST_WEBAUTH ! fallback if device doesn't do 802.1X
SW1(config-if)# exit

# Verify
SW1# show dot1x all                               ! 802.1X status on all ports
SW1# show dot1x interface fastethernet 0/5        ! port auth state machine
SW1# show authentication sessions                 ! authenticated sessions (user, method, VLAN)
```

---

## 12. RADIUS & TACACS+ — AAA
**OSI: L7 (Application) over L4 UDP (RADIUS) or TCP (TACACS+)**

**AAA** = Authentication, Authorisation, Accounting. For network device management (SSH, console), use **TACACS+** (Cisco proprietary — separates auth/authz/acct, encrypts the full payload). For network access control (802.1X, VPN), use **RADIUS** (open standard).

```
# --- TACACS+ for device management (SSH, console) ---
R1(config)# aaa new-model

R1(config)# tacacs server CORP_TACACS
R1(config-server-tacacs)# address ipv4 10.10.10.60
R1(config-server-tacacs)# key tacacs_secret
R1(config-server-tacacs)# exit

# Authentication: check TACACS+ first, fall back to local if server unreachable
R1(config)# aaa authentication login MGMT_AUTH group tacacs+ local

# Authorisation: command-level authorisation (every command is checked)
R1(config)# aaa authorization exec MGMT_AUTHZ group tacacs+ local
R1(config)# aaa authorization commands 15 MGMT_AUTHZ group tacacs+ local

# Accounting: log every command to TACACS+ server
R1(config)# aaa accounting exec default start-stop group tacacs+
R1(config)# aaa accounting commands 15 default start-stop group tacacs+

# Apply to VTY and console lines
R1(config)# line vty 0 4
R1(config-line)# login authentication MGMT_AUTH
R1(config-line)# authorization exec MGMT_AUTHZ
R1(config-line)# exit

R1(config)# line console 0
R1(config-line)# login authentication MGMT_AUTH
R1(config-line)# exit

# Verify
R1# show tacacs                               ! TACACS+ server status, success/failure counts
R1# test aaa group tacacs+ admin cisco123 new-code   ! test a login credential

# --- RADIUS for 802.1X / VPN ---
R1(config)# radius server CORP_RADIUS
R1(config-radius-server)# address ipv4 10.10.10.50 auth-port 1812 acct-port 1813
R1(config-radius-server)# key radius_secret
R1(config-radius-server)# exit

R1# show radius server-group all              ! configured server groups
R1# debug radius                              ! packet-level RADIUS trace
```

---

## 13. ASA High Availability — Active/Standby Failover
**OSI: L3–L7 — replicates stateful connection table**

Two ASAs in an Active/Standby pair share the same configuration and connection state. If the Active unit fails, the Standby takes over in under a second — existing sessions survive because the L4 connection table was replicated.

```
# --- Primary ASA (Active) ---
FW1(config)# interface gigabitethernet 0/3
FW1(config-if)# description FAILOVER_LINK
FW1(config-if)# no shutdown
FW1(config-if)# exit

# Failover configuration
FW1(config)# failover
FW1(config)# failover lan unit primary
FW1(config)# failover lan interface FAILOVER gigabitethernet 0/3
FW1(config)# failover key cisco_failover_key            ! shared secret for the failover link
FW1(config)# failover link FAILOVER gigabitethernet 0/3 ! same link for state replication
FW1(config)# failover interface ip FAILOVER 192.168.254.1 255.255.255.252 standby 192.168.254.2

# Enable stateful failover — replicates the connection table so sessions survive failover
FW1(config)# failover replication http                  ! replicate HTTP connections too

# --- Secondary ASA (Standby) ---
# Only needs the following — it pulls the rest of the config from primary
FW2(config)# failover
FW2(config)# failover lan unit secondary
FW2(config)# failover lan interface FAILOVER gigabitethernet 0/3
FW2(config)# failover key cisco_failover_key
FW2(config)# failover interface ip FAILOVER 192.168.254.1 255.255.255.252 standby 192.168.254.2

# Verify
FW1# show failover                                      ! Active/Standby roles, link status
FW1# show failover state                                ! current state machine status
FW1# show failover statistics                           ! replicated packets, errors
# Force manual failover (for maintenance)
FW1# no failover active                                 ! demote primary to Standby
```

---

## 14. ASA Threat Detection & Botnet Traffic Filter
**OSI: L7 (Application) — dynamic reputation-based blocking**

The ASA can detect scanning attacks (DoS, port sweeps) using basic and advanced threat detection. The Botnet Traffic Filter downloads a Cisco-maintained dynamic blacklist of known malicious IPs/domains and blocks matching traffic automatically.

```
# --- Basic Threat Detection (tracks drop rates per interface) ---
FW1(config)# threat-detection basic-threat

# --- Advanced Threat Detection (per-host/port statistics) ---
FW1(config)# threat-detection statistics
FW1(config)# threat-detection statistics host
FW1(config)# threat-detection statistics port
FW1(config)# threat-detection statistics protocol
FW1(config)# threat-detection statistics access-list

# --- Scanning Threat Detection (auto-shun hosts that do port scans) ---
FW1(config)# threat-detection scanning-threat shun except object-group TRUSTED_HOSTS
# Shunned hosts are added to a dynamic ACL — no manual intervention needed

# --- Botnet Traffic Filter ---
# Requires a valid license and DNS inspection enabled

# Enable dynamic blacklist download from Cisco Talos Intelligence
FW1(config)# dynamic-filter updater-client enable
FW1(config)# dynamic-filter use-database                        ! use downloaded DB

# Enable botnet filtering on interfaces
FW1(config)# dynamic-filter enable interface outside
FW1(config)# dynamic-filter enable interface inside
FW1(config)# dynamic-filter drop blacklist interface outside     ! auto-drop blacklisted IPs

# Verify
FW1# show threat-detection statistics host top 10              ! top 10 attacking hosts
FW1# show threat-detection scanning-threat                     ! active scanning detections
FW1# show dynamic-filter statistics                            ! botnet filter hit counts
FW1# show dynamic-filter reports top threat 20                 ! top 20 threats from blacklist
FW1# show shun                                                 ! currently shunned IPs
```

---

## 15. ASA VPN — Remote Access (AnyConnect SSL/IKEv2)
**OSI: L4–L7 (TLS over TCP 443, or IKEv2 over UDP 500/4500)**

Cisco AnyConnect provides SSL-based (TLS) or IKEv2-based remote access. The client authenticates, the ASA assigns an IP from an internal pool, and the client's traffic is tunnelled back to the corporate network.

```
# Enable WebVPN (AnyConnect SSL)
FW1(config)# webvpn
FW1(config-webvpn)# enable outside              ! listen on outside interface
FW1(config-webvpn)# anyconnect image disk0:/anyconnect-linux64-4.10.pkg 1
FW1(config-webvpn)# anyconnect enable
FW1(config-webvpn)# exit

# IP address pool for VPN clients
FW1(config)# ip local pool VPN_POOL 10.100.0.1-10.100.0.254 mask 255.255.255.0

# Group policy — applies to a group of VPN users
FW1(config)# group-policy GP_REMOTEVPN internal
FW1(config)# group-policy GP_REMOTEVPN attributes
FW1(config-group-policy)# vpn-tunnel-protocol ssl-client ikev2   ! allow both
FW1(config-group-policy)# split-tunnel-policy tunnelall           ! force all traffic through VPN
FW1(config-group-policy)# dns-server value 10.10.10.53
FW1(config-group-policy)# exit

# Tunnel group — ties auth method, address pool, and group policy together
FW1(config)# tunnel-group CORP_VPN type remote-access
FW1(config)# tunnel-group CORP_VPN general-attributes
FW1(config-tunnel-general)# address-pool VPN_POOL
FW1(config-tunnel-general)# default-group-policy GP_REMOTEVPN
FW1(config-tunnel-general)# authentication-server-group CORP_RADIUS   ! RADIUS auth
FW1(config-tunnel-general)# exit
FW1(config)# tunnel-group CORP_VPN webvpn-attributes
FW1(config-tunnel-webvpn)# group-alias "Corporate VPN" enable    ! shown to users
FW1(config-tunnel-webvpn)# exit

# IKEv2 configuration (AnyConnect IPsec/IKEv2 mode — faster than SSL)
FW1(config)# crypto ikev2 enable outside
FW1(config)# crypto ikev2 policy 10
FW1(config-ikev2-policy)# encryption aes-256
FW1(config-ikev2-policy)# integrity sha256
FW1(config-ikev2-policy)# group 14
FW1(config-ikev2-policy)# exit

# Verify
FW1# show vpn-sessiondb anyconnect                              ! active AnyConnect sessions
FW1# show vpn-sessiondb detail anyconnect                       ! full session detail per user
FW1# show crypto ikev2 sa                                       ! IKEv2 phase 1 SAs
FW1# show webvpn anyconnect                                     ! AnyConnect images loaded
```

---

## 16. Cisco IOS IPS — Intrusion Prevention System
**OSI: L3–L7 (deep packet inspection)**

IOS IPS (using Cisco Signature Definition Files — SDF) inspects traffic inline and can drop or reset connections matching known attack signatures. It is an in-path L7 inspection engine built into IOS.

```
# Create a directory for IPS signature files
R1# mkdir flash:/ips

# Configure IPS using the basic signature set
R1(config)# ip ips config location flash:/ips
R1(config)# ip ips name IPS_RULE                    ! name the IPS rule set

# Apply IPS to an interface (inspect both directions)
R1(config)# interface gigabitethernet 0/1           ! WAN-facing interface
R1(config-if)# ip ips IPS_RULE in                   ! inspect inbound (from Internet)
R1(config-if)# ip ips IPS_RULE out                  ! inspect outbound (to Internet)
R1(config-if)# exit

# Tune specific signatures (disable false positives, raise severity)
R1(config)# ip ips signature-definition
R1(config-sigdef)# signature 2004 0                 ! signature ID 2004, subsig 0 (ICMP flood)
R1(config-sigdef-sig)# status
R1(config-sigdef-sig-status)# retired false          ! activate signature
R1(config-sigdef-sig-status)# enabled true
R1(config-sigdef-sig-status)# exit
R1(config-sigdef-sig)# engine
R1(config-sigdef-sig-engine)# event-action produce-alert  ! generate an alert
R1(config-sigdef-sig-engine)# event-action deny-packet-inline  ! drop the packet
R1(config-sigdef-sig-engine)# exit
R1(config-sigdef-sig)# exit
R1(config-sigdef)# exit

# Verify
R1# show ip ips configuration                        ! IPS rules, signature file, interfaces
R1# show ip ips statistics                           ! signature hit counts, dropped packets
R1# show ip ips signatures count                     ! how many signatures are loaded
```

---

## 17. NetFlow — Traffic Telemetry
**OSI: L3–L4 (collects flow records); exported via L7 UDP**

NetFlow records every IP flow (5-tuple: src IP, dst IP, src port, dst port, protocol) with byte/packet counts and exports the records to a collector. Used for capacity planning, anomaly detection, and security forensics.

```
# Enable NetFlow on interfaces (L3 — monitors IP flows)
R1(config)# interface gigabitethernet 0/0
R1(config-if)# ip flow ingress                       ! capture inbound flows
R1(config-if)# ip flow egress                        ! capture outbound flows
R1(config-if)# exit

R1(config)# interface gigabitethernet 0/1
R1(config-if)# ip flow ingress
R1(config-if)# ip flow egress
R1(config-if)# exit

# Define the NetFlow collector (where records are sent)
R1(config)# ip flow-export version 9                 ! NetFlow v9 (flexible, template-based)
R1(config)# ip flow-export destination 10.10.10.200 2055   ! collector IP and UDP port
R1(config)# ip flow-export source gigabitethernet 0/0      ! source interface for exports

# Tune cache behaviour
R1(config)# ip flow-cache timeout active 1           ! export active flows every 1 minute
R1(config)# ip flow-cache timeout inactive 15        ! export idle flows after 15 seconds

# Flexible NetFlow (IOS 15+) — more granular, supports custom flow records
R1(config)# flow record MY_FLOW_RECORD
R1(config-flow-record)# match ipv4 source address
R1(config-flow-record)# match ipv4 destination address
R1(config-flow-record)# match transport source-port
R1(config-flow-record)# match transport destination-port
R1(config-flow-record)# collect counter bytes
R1(config-flow-record)# collect counter packets
R1(config-flow-record)# exit

R1(config)# flow exporter MY_EXPORTER
R1(config-flow-exporter)# destination 10.10.10.200
R1(config-flow-exporter)# transport udp 2055
R1(config-flow-exporter)# export-protocol netflow-v9
R1(config-flow-exporter)# exit

R1(config)# flow monitor MY_MONITOR
R1(config-flow-monitor)# record MY_FLOW_RECORD
R1(config-flow-monitor)# exporter MY_EXPORTER
R1(config-flow-monitor)# exit

R1(config)# interface gigabitethernet 0/1
R1(config-if)# ip flow monitor MY_MONITOR input
R1(config-if)# exit

# Verify
R1# show ip flow export                              ! export statistics, collector address
R1# show ip cache flow                               ! active flow cache (src/dst IP, port, bytes)
R1# show ip cache verbose flow                       ! includes interface and ToS
```

---

## 18. SNMP — Simple Network Management Protocol
**OSI: L7 (Application) over L4 UDP port 161 (queries) / 162 (traps)**

SNMP lets a Network Management System (NMS) poll device statistics (CPU, interface counters, routing table) and receive asynchronous **traps** (alerts) when events occur. Use **SNMPv3** in production — it authenticates and encrypts; SNMPv1/v2c send community strings in cleartext.

```
# --- SNMPv3 (recommended — authenticated + encrypted) ---
R1(config)# snmp-server view MGMT_VIEW iso included        ! what OIDs this view covers
R1(config)# snmp-server group MGMT_GROUP v3 priv read MGMT_VIEW write MGMT_VIEW
R1(config)# snmp-server user admin MGMT_GROUP v3 auth sha adminauth priv aes 128 adminpriv

# SNMP traps — send alerts to NMS
R1(config)# snmp-server host 10.10.10.200 version 3 priv admin
R1(config)# snmp-server enable traps snmp linkdown linkup
R1(config)# snmp-server enable traps bgp
R1(config)# snmp-server enable traps ospf state-change
R1(config)# snmp-server enable traps cpu threshold rising 80 interval 60

# SNMP source interface (use a stable loopback)
R1(config)# snmp-server trap-source loopback0
R1(config)# snmp-server contact "NOC Team noc@corp.example"
R1(config)# snmp-server location "Data Centre Rack A12"

# --- SNMPv2c (legacy — only if NMS doesn't support v3) ---
R1(config)# snmp-server community public RO             ! read-only community (DO NOT use "public")
R1(config)# snmp-server community netmgmt RW            ! read-write (high risk — restrict with ACL)
R1(config)# snmp-server community netmgmt RW 50         ! restrict to ACL 50 hosts

# Verify
R1# show snmp                                           ! SNMP statistics, trap host, contact
R1# show snmp user                                      ! SNMPv3 users
R1# show snmp group                                     ! SNMPv3 groups and views
```

---

## 19. IP SLA — Proactive Path Monitoring
**OSI: L3–L7 (synthesises test traffic to verify path health)**

IP SLA generates synthetic test traffic (ICMP echo, UDP echo, HTTP GET, jitter probe) on a schedule and measures delay, jitter, and packet loss. Combined with **Tracked Objects** and **HSRP/floating static routes**, it enables automatic failover when a path degrades.

```
# IP SLA 1: ICMP echo to ISP gateway every 5 seconds
R1(config)# ip sla 1
R1(config-ip-sla)# icmp-echo 203.0.113.2 source-interface gigabitethernet 0/1
R1(config-ip-sla-echo)# frequency 5                   ! probe every 5 seconds
R1(config-ip-sla-echo)# timeout 2000                  ! fail after 2000 ms (2 seconds)
R1(config-ip-sla-echo)# threshold 100                 ! RTT threshold: warn if > 100ms
R1(config-ip-sla-echo)# exit
R1(config-ip-sla)# exit

# Schedule it to start now and run forever
R1(config)# ip sla schedule 1 life forever start-time now

# IP SLA 2: UDP jitter probe (for VoIP quality monitoring)
R1(config)# ip sla 2
R1(config-ip-sla)# udp-jitter 10.20.20.10 5000 num-packets 20 interval 20
R1(config-ip-sla-jitter)# frequency 60
R1(config-ip-sla-jitter)# exit
R1(config-ip-sla)# exit
R1(config)# ip sla schedule 2 life forever start-time now

# Track object — monitors SLA return code (reachable = up / timeout = down)
R1(config)# track 1 ip sla 1 reachability

# Floating static route — only active while ISP1 is reachable
R1(config)# ip route 0.0.0.0 0.0.0.0 203.0.113.2 track 1          ! primary default via ISP1
R1(config)# ip route 0.0.0.0 0.0.0.0 203.0.114.2 10               ! backup via ISP2 (AD=10)

# Verify
R1# show ip sla statistics 1                            ! latest probe result, RTT, success/fail
R1# show ip sla statistics 2 details                    ! jitter, MOS score, packet loss
R1# show ip sla configuration 1                         ! probe parameters
R1# show track 1                                        ! track object state (Up/Down)
```

---

## 20. SDN & Cisco DNA Centre Concepts
**OSI: All layers (centralised control plane)**

Traditional networking is distributed — each router/switch runs its own control plane. **SDN (Software-Defined Networking)** centralises the control plane in a controller, leaving devices as simple forwarding engines. **Cisco DNA Centre** is Cisco's SDN controller for enterprise networks.

### Key concepts

| Term | Meaning |
|---|---|
| **Control plane** | Makes routing/switching decisions (runs on the controller in SDN) |
| **Data plane** | Forwards packets based on control-plane instructions (stays on device) |
| **Management plane** | SSH, SNMP, NETCONF — how you configure the device |
| **Southbound API** | Controller → Device (OpenFlow, NETCONF/YANG, RESTCONF, Cisco OpFlex) |
| **Northbound API** | Applications → Controller (REST/JSON — your scripts call this) |
| **Intent-based networking** | You declare *what* you want; DNA Centre figures out *how* |
| **SD-Access** | Cisco's campus fabric (LISP + VXLAN + ISE) over DNA Centre |
| **SD-WAN (Viptela)** | Cisco's WAN overlay — vManage (controller), vSmart (control plane), vEdge (router) |

### NETCONF / RESTCONF on IOS-XE (replace CLI for automation)

```
# Enable NETCONF (XML/YANG over SSH, port 830)
R1(config)# netconf-yang

# Enable RESTCONF (REST API over HTTPS, port 443)
R1(config)# restconf
R1(config)# ip http secure-server                ! RESTCONF requires HTTPS

# Create a local user with full privilege for API access
R1(config)# username apiuser privilege 15 secret api_password

# Verify NETCONF
R1# show netconf-yang sessions
R1# show netconf-yang datastores

# Example RESTCONF GET (from a Linux/Python client):
# curl -k -u apiuser:api_password \
#      https://10.10.10.1/restconf/data/ietf-interfaces:interfaces \
#      -H "Accept: application/yang-data+json"

# Example RESTCONF PATCH (change interface description):
# curl -k -u apiuser:api_password -X PATCH \
#      https://10.10.10.1/restconf/data/ietf-interfaces:interfaces/interface=GigabitEthernet0%2F0 \
#      -H "Content-Type: application/yang-data+json" \
#      -d '{"ietf-interfaces:interface": {"description": "Uplink to Core"}}'
```

### Ansible for Cisco IOS (network automation)

```yaml
# Example Ansible playbook — push VLAN config to multiple switches
# File: deploy_vlans.yml
---
- name: Deploy VLANs to access switches
  hosts: access_switches
  gather_facts: no
  tasks:
    - name: Create VLANs
      cisco.ios.ios_vlans:
        config:
          - vlan_id: 10
            name: SALES
          - vlan_id: 20
            name: HR
        state: merged

    - name: Set trunk allowed VLANs
      cisco.ios.ios_l2_interfaces:
        config:
          - name: GigabitEthernet0/1
            trunk:
              allowed_vlans: "10,20,30"
        state: merged
```

---

## Advanced Troubleshooting Hierarchy

Work through these layers when standard `show` commands don't reveal the problem:

```
# 1. Confirm physical path end-to-end
traceroute 8.8.8.8 source gigabitethernet 0/0   ! test with specific source interface
ping 8.8.8.8 repeat 100 size 1472 df-bit        ! test MTU (1472 + 28 = 1500 byte frames)

# 2. Verify CEF (fast-path forwarding)
show ip cef 10.20.20.0/24                        ! CEF entry — if missing, packets punt to process-level
show ip cef exact-route 10.10.10.5 10.20.20.10  ! exact CEF lookup for a src/dst pair

# 3. Embedded Packet Capture (non-disruptive traffic capture on-device)
R1(config)# ip access-list extended CAPTURE_ACL
R1(config-ext-nacl)# permit ip host 10.10.10.5 any
R1(config-ext-nacl)# exit
R1# monitor capture CAP access-list CAPTURE_ACL interface gigabitethernet 0/0 both
R1# monitor capture CAP start
# ... let it run, then stop
R1# monitor capture CAP stop
R1# monitor capture CAP export flash:/cap.pcap   ! export for Wireshark analysis
R1# show monitor capture CAP buffer brief        ! view on-device

# 4. EEM (Embedded Event Manager) — trigger a script on an event
R1(config)# event manager applet LOG_OSPF_DOWN
R1(config-applet)# event syslog pattern "OSPF.*neighbor.*down"
R1(config-applet)# action 1.0 syslog msg "ALERT: OSPF neighbour went down — checking interfaces"
R1(config-applet)# action 2.0 cli command "show ip ospf neighbor"
R1(config-applet)# action 3.0 cli command "show interfaces"
R1(config-applet)# exit

# 5. Conditional debugging (reduce debug output to one host)
R1# debug ip packet 101 detail                   ! only debug traffic matching ACL 101
R1# debug ip ospf adj                            ! OSPF adjacency debug
R1# debug ip bgp 203.0.113.2 events              ! BGP events for one peer only
R1# undebug all                                  ! ALWAYS turn off when done
```

---

## Quick Reference — Advanced IOS Modes

| From | Command | To |
|---|---|---|
| Global Config | `crypto ikev2 proposal <name>` | IKEv2 Proposal Config |
| Global Config | `crypto ipsec profile <name>` | IPsec Profile Config |
| Global Config | `router bgp <asn>` | BGP Config `(config-router)#` |
| Global Config | `ip vrf <name>` | VRF Config `(config-vrf)#` |
| Global Config | `policy-map <name>` | Policy Map Config `(config-pmap)#` |
| Policy Map | `class <name>` | Policy Map Class `(config-pmap-c)#` |
| Global Config | `flow record <name>` | Flow Record Config `(config-flow-record)#` |
| Global Config | `event manager applet <name>` | EEM Applet Config `(config-applet)#` |
| Global Config | `zone security <name>` | Zone Security Config `(config-sec-zone)#` |
| Any config sub-mode | `end` or `Ctrl+Z` | Privileged EXEC `#` |

---

> **Golden rule for advanced troubleshooting:**  
> Verify the **control plane** (routing tables, OSPF/BGP adjacencies, HSRP state) before assuming a **data plane** (CEF, ACL, NAT) problem.  
> Control plane wrong → routing loop or black hole.  
> Data plane wrong → packets arrive at the right device but get dropped or misforwarded.  
> Management plane wrong → you can't get in to look.  
> Fix in order: Management → Control → Data.
