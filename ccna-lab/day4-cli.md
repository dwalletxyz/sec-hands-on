# CCNA Day 4 — Cisco CLI Hands-On Reference (OSI-Mapped)

> **Topology assumed:** Two switches (SW1, SW2) connected via trunk, one router (R1) for inter-VLAN routing, one Cisco ASA firewall (FW1) between the LAN and the Internet, and a few end-hosts.  
> Work through each section **in order** — later sections depend on earlier ones.

---

## OSI Layer Quick Reference

| Layer | Name         | PDU        | Key Protocols / Concepts              | Cisco CLI lives here |
|-------|--------------|------------|----------------------------------------|----------------------|
| 7     | Application  | Data       | HTTP, FTP, SSH, Telnet, DNS, DHCP      | SSH config, DHCP pool, NTP |
| 6     | Presentation | Data       | Encryption, encoding                   | `crypto key`, `service password-encryption` |
| 5     | Session      | Data       | Session establishment/teardown         | VTY lines, `line console` |
| 4     | Transport    | Segment    | TCP/UDP, port numbers                  | ACL port matching, NAT translations |
| 3     | Network      | Packet     | IP addressing, routing, ICMP           | `ip address`, `ip route`, routing protocols |
| 2     | Data Link    | Frame      | MAC, VLANs, STP, EtherChannel, 802.1Q | `switchport`, `vlan`, `spanning-tree` |
| 1     | Physical     | Bit        | Cables, speed, duplex, signals         | `duplex`, `speed`, `no shutdown` |

> **Rule of thumb:** Switches primarily operate at **L2**. Routers at **L3**. Firewalls span **L3–L7**. Every CLI command you type ultimately configures behaviour at one or more of these layers.

---

## 1. Initial Device Setup
**OSI: L1 (physical power-on) → L5–L7 (management sessions)**

This section gets the device reachable and secured before anything else. Without it, remote sessions (L5–L7) cannot be established securely.

```
# Enter privileged EXEC mode
Router> enable

# Enter global configuration mode
Router# configure terminal

# Set the hostname — affects how the device identifies itself in management sessions (L5–L7)
Router(config)# hostname SW1

# Disable DNS lookup — prevents the CLI from treating typos as hostnames (L7 DNS)
SW1(config)# no ip domain-lookup

# Set a privileged EXEC secret — protects management access (L5 session security)
SW1(config)# enable secret cisco123

# Encrypt all plaintext passwords in the config (L6 — presentation/encoding)
SW1(config)# service password-encryption

# Banner — shown to users at login (L7 application layer messaging)
SW1(config)# banner motd # Authorized Access Only #

# Save configuration to NVRAM
SW1# write memory
SW1# copy running-config startup-config
```

---

## 2. Console & VTY Line Security
**OSI: L5 (Session) + L7 (Application — Telnet/SSH)**

Console and VTY lines are the session endpoints where management traffic arrives. Securing them controls who can open a session (L5) using which application protocol (L7).

```
# Console port — physical direct connection (L1 wire → L5 session)
SW1(config)# line console 0
SW1(config-line)# password console123
SW1(config-line)# login
SW1(config-line)# exec-timeout 5 0        ! idle session timeout — L5 session teardown
SW1(config-line)# exit

# VTY lines — remote Telnet/SSH sessions (L7 application → L5 session)
SW1(config)# line vty 0 4
SW1(config-line)# password vty123
SW1(config-line)# login
SW1(config-line)# transport input telnet ssh   ! which L7 protocols are allowed
SW1(config-line)# exec-timeout 5 0
SW1(config-line)# exit
```

**OSI connection:** `transport input ssh` restricts which L7 protocol can establish a L5 session over a L4 TCP connection (port 22 for SSH, 23 for Telnet).

---

## 3. Management IP on the Switch (SVI)
**OSI: L3 (Network) — IP address on a logical interface**

A Layer 2 switch has no IP by default. Assigning an IP to a Switch Virtual Interface (SVI) gives the switch a L3 identity so it can be reached over the network for management.

```
# SVI for management (logical L3 interface mapped to a L2 VLAN)
SW1(config)# interface vlan 1
SW1(config-if)# ip address 192.168.1.10 255.255.255.0   ! L3 address assignment
SW1(config-if)# no shutdown                              ! L1 — bring the interface up
SW1(config-if)# exit

# Default gateway — tells the switch where to send packets for other networks (L3 routing decision)
SW1(config)# ip default-gateway 192.168.1.1
```

**OSI connection:** The SVI is a L2→L3 boundary. The VLAN tag is stripped at L2; the IP address makes the device reachable at L3.

---

## 4. Physical Interface — Speed & Duplex
**OSI: L1 (Physical)**

Before any higher-layer protocol works, the physical link must be up at the right speed and duplex. Mismatches here cause high error rates even though the link shows "up."

```
SW1(config)# interface fastethernet 0/1
SW1(config-if)# speed 100            ! L1 — signal rate in Mbps (10 | 100 | 1000 | auto)
SW1(config-if)# duplex full          ! L1 — half = one direction at a time; full = both
SW1(config-if)# no shutdown          ! L1 — enables the port (activates the transceiver)
SW1(config-if)# exit

# Verify physical state
SW1# show interfaces fastethernet 0/1    ! shows speed, duplex, input/output errors (L1 stats)
SW1# show interfaces status              ! one-line L1/L2 summary per port
```

**OSI connection:** Speed and duplex are purely L1 concerns. Errors counted here (runts, giants, CRC) all indicate L1 signal problems before any frame (L2) can even be decoded.

---

## 5. VLAN Creation and Port Assignment
**OSI: L2 (Data Link)**

VLANs are a L2 concept — they segment a single physical switch into multiple logical broadcast domains. Each VLAN is its own L2 network; frames stay inside their VLAN until a L3 router forwards them out.

```
# Create VLANs (L2 broadcast domain segmentation)
SW1(config)# vlan 10
SW1(config-vlan)# name SALES
SW1(config-vlan)# exit

SW1(config)# vlan 20
SW1(config-vlan)# name HR
SW1(config-vlan)# exit

SW1(config)# vlan 30
SW1(config-vlan)# name IT
SW1(config-vlan)# exit

# Assign access ports — the port belongs to exactly one L2 VLAN
SW1(config)# interface fastethernet 0/1
SW1(config-if)# switchport mode access        ! L2 — port carries untagged frames for one VLAN
SW1(config-if)# switchport access vlan 10     ! L2 — which VLAN those frames belong to
SW1(config-if)# exit

SW1(config)# interface fastethernet 0/2
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 20
SW1(config-if)# exit

SW1(config)# interface fastethernet 0/3
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 30
SW1(config-if)# exit

# Verify — shows VLAN IDs, names, and assigned ports (all L2 information)
SW1# show vlan brief
SW1# show interfaces fastethernet 0/1 switchport
SW1# show mac address-table vlan 10    ! learned MAC→port mappings (L2 forwarding table)
```

**OSI connection:** The switch makes forwarding decisions using MAC addresses (L2). It never looks at IP addresses (L3) for intra-VLAN traffic. The VLAN ID is carried inside the 802.1Q tag added at L2.

---

## 6. Trunk Links Between Switches
**OSI: L2 (Data Link) — 802.1Q tagging**

A trunk carries frames from multiple VLANs over a single link. The switch adds a 4-byte **802.1Q tag** (a L2 header field) to each frame so the receiving switch knows which VLAN it belongs to.

```
SW1(config)# interface gigabitethernet 0/1
SW1(config-if)# switchport trunk encapsulation dot1q   ! L2 — use 802.1Q tagging standard
SW1(config-if)# switchport mode trunk                  ! L2 — this port carries tagged frames for multiple VLANs
SW1(config-if)# switchport trunk allowed vlan 10,20,30 ! L2 — only these VLANs cross this trunk
SW1(config-if)# switchport trunk native vlan 99        ! L2 — frames on this VLAN are NOT tagged (security: change from default VLAN 1)
SW1(config-if)# no shutdown
SW1(config-if)# exit

# Verify
SW1# show interfaces gigabitethernet 0/1 trunk   ! shows trunking mode, encapsulation, allowed VLANs (L2)
SW1# show interfaces trunk
```

**OSI connection:** The 802.1Q tag is inserted into the Ethernet frame header at L2 — between the source MAC and the EtherType field. The router (L3) sees through the tag only on subinterfaces configured with `encapsulation dot1q`.

---

## 7. Inter-VLAN Routing — Router-on-a-Stick (ROAS)
**OSI: L2 → L3 boundary**

Traffic between VLANs must cross a L3 boundary. The router receives a tagged L2 frame on a subinterface, strips the tag, reads the destination IP (L3), looks up its routing table, and forwards the packet out another subinterface with the new VLAN tag.

```
# Physical interface — just L1/L2, no IP
R1(config)# interface gigabitethernet 0/0
R1(config-if)# no shutdown
R1(config-if)# exit

# Subinterface for VLAN 10 — where L2 tag meets L3 IP
R1(config)# interface gigabitethernet 0/0.10
R1(config-subif)# encapsulation dot1q 10         ! L2 — strip/add 802.1Q tag for VLAN 10
R1(config-subif)# ip address 10.10.10.1 255.255.255.0  ! L3 — gateway IP for VLAN 10 hosts
R1(config-subif)# exit

R1(config)# interface gigabitethernet 0/0.20
R1(config-subif)# encapsulation dot1q 20
R1(config-subif)# ip address 10.20.20.1 255.255.255.0
R1(config-subif)# exit

R1(config)# interface gigabitethernet 0/0.30
R1(config-subif)# encapsulation dot1q 30
R1(config-subif)# ip address 10.30.30.1 255.255.255.0
R1(config-subif)# exit

# Verify
R1# show ip interface brief             ! L3 — IP address and status per interface
R1# show interfaces gigabitethernet 0/0.10
```

> Host default gateways: VLAN10 → `10.10.10.1` | VLAN20 → `10.20.20.1` | VLAN30 → `10.30.30.1`

**OSI connection:** `encapsulation dot1q` is a L2 instruction. `ip address` is a L3 instruction. The subinterface is the point where a L2 frame is decoded and handed up to the L3 IP process.

---

## 8. SVI Inter-VLAN Routing (Layer 3 Switch)
**OSI: L2 + L3 — routing built into the switch**

A multilayer switch has hardware that can route between SVIs (L3 virtual interfaces) at wire speed, without needing a separate router.

```
# ip routing enables the L3 routing process on the switch (off by default)
SW1(config)# ip routing

SW1(config)# interface vlan 10
SW1(config-if)# ip address 10.10.10.1 255.255.255.0   ! L3 gateway for VLAN 10
SW1(config-if)# no shutdown
SW1(config-if)# exit

SW1(config)# interface vlan 20
SW1(config-if)# ip address 10.20.20.1 255.255.255.0
SW1(config-if)# no shutdown
SW1(config-if)# exit

SW1(config)# interface vlan 30
SW1(config-if)# ip address 10.30.30.1 255.255.255.0
SW1(config-if)# no shutdown
SW1(config-if)# exit

SW1# show ip route   ! L3 routing table — connected routes appear automatically
```

---

## 9. Static Routing
**OSI: L3 (Network)**

Static routes manually tell the router how to reach a network it is not directly connected to. The router uses the L3 routing table to make forwarding decisions hop-by-hop.

```
# ip route <network> <mask> <next-hop>
# The router looks at the destination IP (L3) and matches it against this table
R1(config)# ip route 192.168.2.0 255.255.255.0 192.168.1.2

# Default route — catch-all when no specific match exists (L3 gateway of last resort)
R1(config)# ip route 0.0.0.0 0.0.0.0 203.0.113.1

# Verify
R1# show ip route          ! full L3 routing table (C=connected, S=static)
R1# show ip route static   ! static routes only
```

**OSI connection:** Every `ip route` entry is a L3 construct. The router never looks at MAC addresses (L2) to make routing decisions — only destination IP (L3).

---

## 10. Dynamic Routing — OSPF (single area)
**OSI: L3 (Network)**

Instead of manually adding static routes, OSPF routers advertise their directly connected networks to each other and build the routing table automatically. OSPF runs directly over IP (protocol number 89) — it is a L3 protocol.

```
# Enable OSPF process 1
R1(config)# router ospf 1

# Advertise networks — tell OSPF which L3 networks to share
# Wildcard mask is the inverse of the subnet mask
R1(config-router)# network 10.10.10.0 0.0.0.255 area 0
R1(config-router)# network 10.20.20.0 0.0.0.255 area 0
R1(config-router)# network 10.30.30.0 0.0.0.255 area 0

# Set router ID manually (best practice — prevents it changing on reboot)
R1(config-router)# router-id 1.1.1.1
R1(config-router)# exit

# Passive interface — don't send OSPF hellos out access ports (no routers there)
R1(config)# router ospf 1
R1(config-router)# passive-interface gigabitethernet 0/0.10
R1(config-router)# exit

# Verify
R1# show ip ospf neighbor          ! L3 — OSPF adjacencies (neighbor IP, state)
R1# show ip ospf interface brief   ! which interfaces are running OSPF
R1# show ip route ospf             ! routes learned via OSPF (marked O)
```

**OSI connection:** OSPF Hello packets are IP packets (L3). Neighbor adjacencies form at L3. The routes it installs are L3 routing-table entries.

---

## 11. SSH Configuration
**OSI: L7 (Application) + L6 (Presentation — encryption) + L4 (Transport — TCP 22)**

SSH is a L7 application protocol that provides encrypted (L6) remote management over a TCP connection (L4, port 22).

```
# Domain name required for RSA key generation (L6 encryption material)
SW1(config)# ip domain-name lab.local

# Generate RSA keys — creates the L6 encryption key pair used by SSH
SW1(config)# crypto key generate rsa modulus 2048

# Local user account — authentication for the L5 session
SW1(config)# username admin privilege 15 secret adminpass

# VTY lines — allow only SSH (L7), use local user database
SW1(config)# line vty 0 4
SW1(config-line)# transport input ssh          ! block Telnet (unencrypted L7)
SW1(config-line)# login local
SW1(config-line)# exit

# Lock SSH to version 2 (more secure — L7 protocol version)
SW1(config)# ip ssh version 2

# Verify
SW1# show ip ssh    ! version, authentication timeout, retries
SW1# show ssh       ! active SSH sessions
```

**OSI connection:** `crypto key generate rsa` works at L6 (encryption). The TCP handshake is L4. The SSH protocol negotiation is L7. All of this rides on a L3 IP path to reach the device.

---

## 12. Spanning Tree Protocol (STP)
**OSI: L2 (Data Link)**

STP prevents L2 loops by blocking redundant paths between switches. It operates purely on MAC addresses and switch bridge IDs — no IP involved. BPDUs (Bridge Protocol Data Units) are L2 frames.

```
# Check STP state — shows root bridge, port roles, port states (all L2)
SW1# show spanning-tree
SW1# show spanning-tree vlan 10

# Set root bridge — lower priority wins the L2 election
SW1(config)# spanning-tree vlan 10 priority 4096
# or macro:
SW1(config)# spanning-tree vlan 10 root primary
SW2(config)# spanning-tree vlan 10 root secondary

# PortFast — skip L2 listening/learning states on access ports (no switches behind them)
SW1(config)# interface fastethernet 0/1
SW1(config-if)# spanning-tree portfast
SW1(config-if)# exit
SW1(config)# spanning-tree portfast default      ! apply to all access ports

# BPDU Guard — if a BPDU (L2 STP frame) arrives on a PortFast port, shut it down
SW1(config)# interface fastethernet 0/1
SW1(config-if)# spanning-tree bpduguard enable
SW1(config-if)# exit
SW1(config)# spanning-tree portfast bpduguard default
```

**OSI connection:** STP BPDUs are Ethernet frames (L2). The bridge ID includes a MAC address. STP has zero knowledge of IP or higher layers.

---

## 13. EtherChannel (Link Aggregation)
**OSI: L1 + L2**

EtherChannel bundles multiple physical links (L1) into one logical link. STP sees one link (L2), so it doesn't block the redundant physical cables. LACP negotiation frames are L2.

```
# Bundle Gi0/1 and Gi0/2 — LACP negotiates at L2
SW1(config)# interface range gigabitethernet 0/1 - 2
SW1(config-if-range)# channel-group 1 mode active    ! LACP active — sends L2 LACP frames
SW1(config-if-range)# exit

# Logical port-channel — configure once here, applies to all physical members
SW1(config)# interface port-channel 1
SW1(config-if)# switchport trunk encapsulation dot1q
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport trunk allowed vlan 10,20,30
SW1(config-if)# exit

# SW2 mirror
SW2(config)# interface range gigabitethernet 0/1 - 2
SW2(config-if-range)# channel-group 1 mode passive   ! LACP passive — responds to L2 frames
SW2(config-if-range)# exit

SW2(config)# interface port-channel 1
SW2(config-if)# switchport trunk encapsulation dot1q
SW2(config-if)# switchport mode trunk
SW2(config-if)# switchport trunk allowed vlan 10,20,30
SW2(config-if)# exit

# Verify
SW1# show etherchannel summary       ! shows bundled ports, protocol, state
SW1# show etherchannel port-channel
```

---

## 14. DHCP Server on a Router
**OSI: L7 (Application) — rides on L4 UDP ports 67/68, L3 IP broadcast/unicast**

DHCP is a L7 application protocol that automatically assigns L3 (IP) configuration to hosts. The exchange uses L4 UDP (source port 68, destination port 67), broadcast at L3 and L2 for discovery.

```
# Exclude gateway and reserved IPs from the pool (L3 IP management)
R1(config)# ip dhcp excluded-address 10.10.10.1 10.10.10.10

# DHCP pool — L3 network parameters given to clients
R1(config)# ip dhcp pool VLAN10_POOL
R1(dhcp-config)# network 10.10.10.0 255.255.255.0   ! L3 subnet
R1(dhcp-config)# default-router 10.10.10.1          ! L3 default gateway
R1(dhcp-config)# dns-server 8.8.8.8                 ! L7 DNS server address
R1(dhcp-config)# lease 7
R1(dhcp-config)# exit

# Verify
R1# show ip dhcp pool
R1# show ip dhcp binding    ! which L3 IP was given to which L2 MAC address
R1# show ip dhcp conflict
```

**OSI connection:** `show ip dhcp binding` perfectly illustrates the L2/L3 relationship — it maps a MAC address (L2) to an IP address (L3) with a lease time (L7).

---

## 15. DHCP Relay (ip helper-address)
**OSI: L3 (Network) — router forwards L7 broadcast as unicast**

DHCP Discover is a L2 broadcast — it cannot cross a router. `ip helper-address` tells the router to intercept that broadcast, replace the source IP with its own SVI IP, and forward it as a L3 unicast to the DHCP server.

```
# On the SVI facing clients — relay DHCP broadcasts to the server
SW1(config)# interface vlan 10
SW1(config-if)# ip helper-address 10.30.30.100   ! server IP — L3 unicast destination
SW1(config-if)# exit
```

**OSI connection:** The host sends a L2 broadcast (DHCP Discover). The router catches it at L3, creates a new IP packet (L3 unicast) to the server. The server's reply comes back unicast and the router forwards it to the client. `ip helper-address` is entirely a L3 operation.

---

## 16. Access Control Lists (ACLs)
**OSI: L3 (Network) + L4 (Transport)**

ACLs filter packets by inspecting L3 headers (source/destination IP) and optionally L4 headers (TCP/UDP port numbers). They are applied to router interfaces or SVIs.

```
# --- Standard ACL — matches source IP only (L3) ---
R1(config)# access-list 10 permit 10.10.10.0 0.0.0.255   ! permit VLAN10 hosts
R1(config)# access-list 10 deny any                       ! implicit deny (always present)

# Apply standard ACL to an interface (inbound = check packets coming IN)
R1(config)# interface gigabitethernet 0/0.20
R1(config-if)# ip access-group 10 in
R1(config-if)# exit

# --- Extended ACL — matches source IP, destination IP, protocol, port (L3 + L4) ---
R1(config)# ip access-list extended BLOCK_TELNET
R1(config-ext-nacl)# deny tcp any any eq 23        ! L4 — block TCP port 23 (Telnet)
R1(config-ext-nacl)# permit ip any any             ! L3 — allow everything else
R1(config-ext-nacl)# exit

# Apply extended ACL
R1(config)# interface gigabitethernet 0/0
R1(config-if)# ip access-group BLOCK_TELNET in
R1(config-if)# exit

# Verify
R1# show access-lists              ! shows each ACL line and hit count
R1# show ip interface gi0/0        ! shows which ACL is applied inbound/outbound
```

**OSI connection:** `permit 10.10.10.0` = L3 match. `eq 23` = L4 match. Extended ACLs can reach up to L4; they never inspect L7 payload (that is a firewall/DPI job).

---

## 17. NAT — Network Address Translation
**OSI: L3 (Network) — rewrites IP header fields**

NAT allows private (RFC 1918) L3 addresses inside to be translated to a public IP when leaving the network. The router rewrites the source IP in the L3 header.

```
# Define which inside addresses get translated (L3 — standard ACL)
R1(config)# access-list 1 permit 10.0.0.0 0.255.255.255

# Define inside and outside interfaces
R1(config)# interface gigabitethernet 0/0       ! LAN-facing
R1(config-if)# ip nat inside
R1(config-if)# exit

R1(config)# interface gigabitethernet 0/1       ! WAN-facing
R1(config-if)# ip nat outside
R1(config-if)# exit

# PAT (overload) — many inside IPs share one outside IP (most common)
R1(config)# ip nat inside source list 1 interface gigabitethernet 0/1 overload

# Verify
R1# show ip nat translations   ! active L3 address mappings
R1# show ip nat statistics
```

**OSI connection:** NAT modifies the source IP address in the L3 IP header. For PAT it also modifies the L4 source port number to track sessions — making PAT a L3+L4 operation.

---

## 18. CDP & LLDP (Device Discovery)
**OSI: L2 (Data Link)**

CDP (Cisco Discovery Protocol) and LLDP (Link Layer Discovery Protocol) send multicast frames at L2 to announce a device's identity and capabilities to directly connected neighbours. They work without any IP address.

```
# CDP — Cisco proprietary, enabled by default
SW1# show cdp neighbors           ! L2 — shows directly connected Cisco devices, interface, platform
SW1# show cdp neighbors detail    ! adds IP address (L3), IOS version
SW1# show cdp entry SW2           ! details for one neighbour

# Disable CDP globally (security — stop advertising to unknown devices)
SW1(config)# no cdp run

# Disable CDP on a specific interface
SW1(config)# interface gigabitethernet 0/1
SW1(config-if)# no cdp enable
SW1(config-if)# exit

# LLDP — open standard (IEEE 802.1AB), use with non-Cisco devices
SW1(config)# lldp run
SW1# show lldp neighbors
SW1# show lldp neighbors detail
```

**OSI connection:** CDP/LLDP frames are sent directly to a multicast MAC address at L2. No IP routing is involved. `show cdp neighbors detail` crosses into L3 by reporting the neighbour's IP, but the protocol itself is L2.

---

## 19. NTP — Network Time Protocol
**OSI: L7 (Application) — UDP port 123, L3 IP**

Accurate time is critical for log correlation, certificate validity, and authentication. NTP is a L7 application that synchronises clocks using UDP (L4) over IP (L3).

```
# Configure R1 as NTP client syncing to a public server (L7 → L3 → L4 UDP 123)
R1(config)# ntp server 216.239.35.0            ! Google's NTP server (L3 IP)
R1(config)# ntp server 216.239.35.4 prefer

# Configure SW1 to get time from R1 (R1 becomes a local NTP server)
SW1(config)# ntp server 10.10.10.1

# Set timezone (local display only, doesn't affect NTP sync)
R1(config)# clock timezone EST -5

# Verify
R1# show ntp status          ! stratum level, sync source, L3 reference IP
R1# show ntp associations    ! peer list with IP (L3) and sync state
R1# show clock               ! current time
```

---

## 20. Port Security
**OSI: L2 (Data Link) — MAC address enforcement**

Port security operates at L2 — it restricts which MAC addresses (L2 identifiers) are allowed on a port. It never looks at IP addresses.

```
SW1(config)# interface fastethernet 0/1
SW1(config-if)# switchport mode access
SW1(config-if)# switchport port-security
SW1(config-if)# switchport port-security maximum 1
SW1(config-if)# switchport port-security mac-address sticky   ! learn the first MAC seen (L2)
SW1(config-if)# switchport port-security violation restrict    ! protect | restrict | shutdown
SW1(config-if)# exit

# Verify
SW1# show port-security                           ! summary across all ports
SW1# show port-security interface fastethernet 0/1
SW1# show port-security address                   ! secured MAC→port mappings (L2 table)
```

**OSI connection:** Sticky MAC learning builds a L2 MAC-to-port binding. A violation is triggered when an unexpected L2 source MAC appears in a frame — entirely a L2 decision with no IP awareness.

---

## 21. Useful Verification & Troubleshooting Commands (OSI-annotated)

```
# ==== L1 — Physical ====
show interfaces fastethernet 0/1    # speed, duplex, input errors, CRC (L1 signal health)
show interfaces status              # up/down per port with speed/duplex

# ==== L2 — Data Link ====
show vlan brief                     # VLAN membership (L2 broadcast domains)
show interfaces trunk               # trunk links, allowed VLANs, 802.1Q encapsulation (L2)
show mac address-table              # learned MAC→port mappings (L2 forwarding)
show spanning-tree                  # STP topology — root bridge, port roles (L2 loop prevention)
show etherchannel summary           # bonded physical links (L1→L2 aggregation)
show cdp neighbors                  # directly connected devices (L2 discovery)

# ==== L3 — Network ====
show ip interface brief             # IP address and status per interface (L3)
show ip route                       # routing table — how to reach each L3 network
show ip ospf neighbor               # OSPF adjacencies (L3 routing protocol)
show ip nat translations            # active NAT mappings (L3 address rewriting)
show access-lists                   # ACL rules with hit counts (L3/L4 filtering)
ping 10.20.20.10                    # ICMP echo — L3 reachability test
traceroute 10.20.20.10              # hop-by-hop L3 path

# ==== L4 — Transport ====
show ip nat translations            # also shows L4 port in PAT entries
show access-lists                   # extended ACLs matching TCP/UDP ports (L4)

# ==== L5–L7 — Session / Application ====
show ssh                            # active SSH sessions (L5 session, L7 app)
show ip dhcp binding                # MAC (L2) → IP (L3) leases from DHCP (L7)
show ntp associations               # NTP peers (L7 app time sync)
show users                          # who is logged in via which line (L5 session)

# ==== Debug (use carefully in production!) ====
debug ip routing                    # L3 routing table changes
debug spanning-tree events          # L2 STP topology changes
debug ip dhcp server events         # L7 DHCP server activity
undebug all                         # turn off ALL debugs immediately
```

---

## 22. Saving & Managing Configuration

```
# Save running config (RAM) to startup config (NVRAM)
SW1# write memory
SW1# copy running-config startup-config

# Backup to TFTP server (L7 TFTP over L4 UDP 69)
SW1# copy running-config tftp:
  Address or name of remote host? 192.168.1.100
  Destination filename? SW1-backup.cfg

# Restore from TFTP
SW1# copy tftp: running-config
  Address or name of remote host? 192.168.1.100
  Source filename? SW1-backup.cfg

# Factory reset
SW1# erase startup-config
SW1# reload
```

---

## 23. Cisco ASA Firewall — Initial Setup
**OSI: L3–L7 (stateful inspection, NAT, application inspection)**

The ASA is a dedicated security appliance. Unlike a router, it tracks connection state (L4 sessions) and can inspect application-layer traffic (L7). Every interface gets a **security level** (0–100): traffic flows freely from higher to lower security by default; from lower to higher it must be explicitly permitted.

```
# Enter privileged EXEC on the ASA
ciscoasa> enable
Password:

# Global configuration mode
ciscoasa# configure terminal

# Set hostname
ciscoasa(config)# hostname FW1

# Configure the INSIDE interface (LAN-facing, highest trust)
FW1(config)# interface gigabitethernet 0/0
FW1(config-if)# nameif inside                    ! logical name used in all policies
FW1(config-if)# security-level 100               ! 100 = most trusted (L3–L7 policy anchor)
FW1(config-if)# ip address 10.10.10.254 255.255.255.0
FW1(config-if)# no shutdown
FW1(config-if)# exit

# Configure the OUTSIDE interface (Internet-facing, zero trust)
FW1(config)# interface gigabitethernet 0/1
FW1(config-if)# nameif outside
FW1(config-if)# security-level 0                 ! 0 = untrusted — block all inbound by default
FW1(config-if)# ip address 203.0.113.1 255.255.255.252
FW1(config-if)# no shutdown
FW1(config-if)# exit

# Configure a DMZ interface (web servers, mail relay — partial trust)
FW1(config)# interface gigabitethernet 0/2
FW1(config-if)# nameif dmz
FW1(config-if)# security-level 50                ! between inside and outside
FW1(config-if)# ip address 172.16.1.254 255.255.255.0
FW1(config-if)# no shutdown
FW1(config-if)# exit

# Save
FW1# write memory
```

**OSI connection:** `security-level` is an ASA concept that maps to L3 (IP flows between subnets). Stateful inspection tracks L4 TCP/UDP sessions so return traffic is automatically permitted without an explicit rule.

---

## 24. ASA — Object Groups & Network Objects
**OSI: L3 (Network) — named IP address groupings used in policy**

Object groups let you name hosts, subnets, and services once and reference them everywhere. This keeps ACLs and NAT rules readable and reduces mistakes.

```
# Network object — a single host or subnet (L3)
FW1(config)# object network OBJ_INSIDE_NET
FW1(config-network-object)# subnet 10.10.10.0 255.255.255.0
FW1(config-network-object)# exit

FW1(config)# object network OBJ_DMZ_SERVER
FW1(config-network-object)# host 172.16.1.10         ! single host (L3 IP)
FW1(config-network-object)# exit

FW1(config)# object network OBJ_PUBLIC_IP
FW1(config-network-object)# host 203.0.113.1
FW1(config-network-object)# exit

# Service object — a protocol/port combination (L4)
FW1(config)# object service SVC_HTTPS
FW1(config-service-object)# service tcp destination eq 443   ! L4 TCP port 443
FW1(config-service-object)# exit

# Network object-group — multiple hosts/subnets in one named group
FW1(config)# object-group network GRP_TRUSTED_HOSTS
FW1(config-network-object-group)# network-object host 10.10.10.5
FW1(config-network-object-group)# network-object host 10.10.10.6
FW1(config-network-object-group)# exit

# Verify
FW1# show object id OBJ_INSIDE_NET
FW1# show object-group id GRP_TRUSTED_HOSTS
```

---

## 25. ASA — NAT (Network Address Translation)
**OSI: L3 (Network) — rewrites IP header; PAT also rewrites L4 ports**

ASA NAT has two styles: **Auto NAT** (tied to a network object, simple) and **Manual NAT** (policy NAT, more control). Both run before the access-list check on inbound traffic.

```
# --- Auto NAT: PAT (overload) for inside hosts going to Internet ---
# All 10.10.10.0/24 hosts share the outside interface IP (most common home/office config)
FW1(config)# object network OBJ_INSIDE_NET
FW1(config-network-object)# subnet 10.10.10.0 255.255.255.0
FW1(config-network-object)# nat (inside,outside) dynamic interface   ! PAT — L3+L4
FW1(config-network-object)# exit

# --- Auto NAT: Static NAT for a DMZ server (1-to-1 mapping) ---
# Public 203.0.113.5 always maps to private 172.16.1.10
FW1(config)# object network OBJ_DMZ_SERVER
FW1(config-network-object)# host 172.16.1.10
FW1(config-network-object)# nat (dmz,outside) static 203.0.113.5    ! static L3 translation
FW1(config-network-object)# exit

# --- Static PAT: forward one public port to an inside server (port forwarding) ---
# External TCP 203.0.113.1:8080 → internal 10.10.10.20:80
FW1(config)# object network OBJ_WEB_SERVER
FW1(config-network-object)# host 10.10.10.20
FW1(config-network-object)# nat (inside,outside) static 203.0.113.1 service tcp 8080 80
FW1(config-network-object)# exit

# Verify
FW1# show nat                        ! all NAT rules and hit counts
FW1# show nat detail
FW1# show xlate                      ! active translation table (like show ip nat translations)
FW1# show conn                       ! active stateful connections (L4 state table)
```

**OSI connection:** Dynamic NAT/PAT modifies L3 source IP and L4 source port. Static NAT modifies the L3 destination IP. The ASA's connection table (L4 state) tracks every TCP/UDP session so return packets are permitted automatically.

---

## 26. ASA — Access Control Lists
**OSI: L3 (Network) + L4 (Transport) + L7 (Application — with inspect)**

ASA ACLs (called access rules) filter traffic crossing an interface. Unlike IOS ACLs, **ASA ACLs are always applied to a named interface** and always filter inbound traffic from that interface's perspective (unless you specify outbound).

```
# --- Allow HTTPS from outside to DMZ server (inbound on outside = from Internet) ---
FW1(config)# access-list OUTSIDE_IN extended permit tcp any host 203.0.113.5 eq 443
FW1(config)# access-list OUTSIDE_IN extended permit tcp any host 203.0.113.5 eq 80
FW1(config)# access-list OUTSIDE_IN extended deny ip any any log   ! explicit deny with logging

# Apply to outside interface (inbound = traffic arriving from Internet)
FW1(config)# access-group OUTSIDE_IN in interface outside

# --- Allow inside hosts to reach DMZ (higher→lower security: would be allowed by default,
#     but explicit rules are best practice) ---
FW1(config)# access-list INSIDE_TO_DMZ extended permit tcp 10.10.10.0 255.255.255.0 172.16.1.0 255.255.255.0 eq 22
FW1(config)# access-list INSIDE_TO_DMZ extended permit tcp 10.10.10.0 255.255.255.0 172.16.1.0 255.255.255.0 eq 443
FW1(config)# access-list INSIDE_TO_DMZ extended deny ip any any log
FW1(config)# access-group INSIDE_TO_DMZ in interface inside

# --- Block a specific inside host from Internet access ---
FW1(config)# access-list INSIDE_OUT extended deny ip host 10.10.10.99 any log
FW1(config)# access-list INSIDE_OUT extended permit ip any any
FW1(config)# access-group INSIDE_OUT in interface inside

# Verify
FW1# show access-list              ! all ACLs with hit counts (matches at L3/L4)
FW1# show access-group             ! which ACL is applied to which interface
FW1# show access-list OUTSIDE_IN   ! specific ACL detail
```

**OSI connection:** `host 203.0.113.5` = L3 destination IP match. `eq 443` = L4 TCP port match. The implicit `deny any any` at the end of every ASA ACL is why outside→inside traffic is blocked unless explicitly permitted.

---

## 27. ASA — Application Inspection (L7 Deep Packet Inspection)
**OSI: L7 (Application)**

The ASA's **Modular Policy Framework (MPF)** lets you apply application-layer inspection to specific traffic flows. Inspection engines understand protocol semantics at L7 (e.g., FTP data channel negotiation, DNS response limits, SIP signalling).

```
# Default inspection policy is already active — verify what's running:
FW1# show service-policy global

# The default policy inspects common protocols automatically:
# DNS, FTP, H323, HTTP, ICMP, SIP, SMTP, TFTP, etc.

# Customize: add HTTP inspection with length limits (L7 HTTP)
FW1(config)# policy-map global_policy
FW1(config-pmap)# class inspection_default
FW1(config-pmap-c)# inspect http                     ! L7 — parse HTTP, block malformed requests

# Add DNS inspection with 512-byte response limit (stops DNS amplification)
FW1(config-pmap-c)# inspect dns preset_dns_map       ! L7 — DNS response length enforcement
FW1(config-pmap-c)# exit
FW1(config-pmap)# exit

# Apply (global_policy is already applied globally by default)
FW1(config)# service-policy global_policy global

# Verify
FW1# show service-policy inspect http
FW1# show service-policy inspect dns
```

**OSI connection:** MPF inspection operates at L7 — it parses application protocol messages (HTTP headers, DNS packets, SIP INVITE). The stateful engine at L4 is what allows the inspection engine to follow a multi-packet L7 conversation.

---

## 28. ASA — Useful Verification & Troubleshooting

```
# ==== Interface & Connectivity ====
FW1# show interface ip brief              ! IP, nameif, security-level, up/down (L1–L3)
FW1# show nameif                          ! nameif-to-interface mapping and security levels

# ==== NAT / Connections ====
FW1# show xlate                           ! active address translations (L3/L4)
FW1# show conn count                      ! number of active stateful connections (L4)
FW1# show conn detail                     ! full L4 connection state table
FW1# show nat detail                      ! NAT rules with hit counts

# ==== ACL / Policy ====
FW1# show access-list                     ! ACL entries and match counts (L3/L4)
FW1# show access-group                    ! which ACL is on which interface
FW1# show service-policy                  ! MPF inspection policies (L7)

# ==== Routing ====
FW1# show route                           ! ASA routing table (L3)
FW1(config)# route outside 0.0.0.0 0.0.0.0 203.0.113.254   ! default route to ISP (L3)

# ==== Logging (critical for security) ====
FW1(config)# logging enable
FW1(config)# logging buffered informational   ! store logs in RAM buffer
FW1(config)# logging trap warnings            ! send warnings+ to syslog
FW1(config)# logging host inside 10.10.10.50  ! syslog server IP (L7 → L3)
FW1# show logging                             ! view buffered logs

# ==== Packet tracer (simulate a packet, see what happens at each layer) ====
FW1# packet-tracer input outside tcp 1.2.3.4 1024 203.0.113.5 443 detailed
# Shows which phase (ACL, NAT, inspect, route) allows or drops the packet
```

---

## 29. Zone-Based Policy Firewall (ZBF) on IOS Router
**OSI: L3–L7 — stateful firewall capability built into IOS**

If you don't have an ASA, a Cisco IOS router can act as a stateful firewall using **Zone-Based Policy Firewall**. Interfaces are assigned to security zones; traffic between zones is inspected by policy maps. Traffic within the same zone is implicitly permitted; traffic between zones is implicitly denied unless a policy allows it.

```
# Step 1: Define zones (logical security boundaries)
R1(config)# zone security INSIDE
R1(config-sec-zone)# exit

R1(config)# zone security OUTSIDE
R1(config-sec-zone)# exit

R1(config)# zone security DMZ
R1(config-sec-zone)# exit

# Step 2: Assign interfaces to zones (one interface = one zone)
R1(config)# interface gigabitethernet 0/0
R1(config-if)# zone-member security INSIDE     ! LAN-facing
R1(config-if)# exit

R1(config)# interface gigabitethernet 0/1
R1(config-if)# zone-member security OUTSIDE    ! WAN/Internet-facing
R1(config-if)# exit

R1(config)# interface gigabitethernet 0/2
R1(config-if)# zone-member security DMZ
R1(config-if)# exit

# Step 3: Class maps — match traffic (L3/L4 criteria)
R1(config)# class-map type inspect match-any CM_INSIDE_TO_OUTSIDE
R1(config-cmap)# match protocol http           ! L7 protocol
R1(config-cmap)# match protocol https
R1(config-cmap)# match protocol dns
R1(config-cmap)# match protocol icmp
R1(config-cmap)# exit

R1(config)# class-map type inspect match-any CM_OUTSIDE_TO_DMZ
R1(config-cmap)# match protocol https
R1(config-cmap)# match protocol http
R1(config-cmap)# exit

# Step 4: Policy maps — what to do with matched traffic
R1(config)# policy-map type inspect PM_INSIDE_TO_OUTSIDE
R1(config-pmap)# class type inspect CM_INSIDE_TO_OUTSIDE
R1(config-pmap-c)# inspect                    ! stateful inspection — track L4 sessions
R1(config-pmap-c)# exit
R1(config-pmap)# class class-default
R1(config-pmap-c)# drop log                   ! drop everything else
R1(config-pmap-c)# exit
R1(config-pmap)# exit

R1(config)# policy-map type inspect PM_OUTSIDE_TO_DMZ
R1(config-pmap)# class type inspect CM_OUTSIDE_TO_DMZ
R1(config-pmap-c)# inspect
R1(config-pmap-c)# exit
R1(config-pmap)# class class-default
R1(config-pmap-c)# drop log
R1(config-pmap-c)# exit
R1(config-pmap)# exit

# Step 5: Zone-pairs — apply policy to a direction (from-zone, to-zone)
R1(config)# zone-pair security ZP_IN_TO_OUT source INSIDE destination OUTSIDE
R1(config-sec-zone-pair)# service-policy type inspect PM_INSIDE_TO_OUTSIDE
R1(config-sec-zone-pair)# exit

R1(config)# zone-pair security ZP_OUT_TO_DMZ source OUTSIDE destination DMZ
R1(config-sec-zone-pair)# service-policy type inspect PM_OUTSIDE_TO_DMZ
R1(config-sec-zone-pair)# exit

# Verify
R1# show zone security                        ! zones and their interface members
R1# show zone-pair security                   ! zone-pairs and applied policies
R1# show policy-map type inspect zone-pair    ! hit counts per class and policy
```

**OSI connection:** Zone assignment is a L3 concept (routed interfaces). Class maps match at L4 (`match protocol`) and L7 (`match protocol http`). The `inspect` action creates a L4 state table entry so return packets are automatically allowed. `drop log` is a L3–L4 decision logged at L7 (syslog).

---

## 30. Firewall Comparison — ASA vs. ZBF vs. ACL-only

| Feature | IOS ACL only | ZBF (IOS) | Cisco ASA |
|---|---|---|---|
| Stateful tracking | ✗ | ✓ | ✓ |
| L7 inspection | ✗ | Partial (CBAC) | Full (MPF + inspect engines) |
| NAT built-in | ✓ | ✓ | ✓ |
| DMZ support | Manual | ✓ (zones) | ✓ (nameif + security-level) |
| Default deny between zones | ✗ (must write deny) | ✓ | ✓ |
| Dedicated hardware | No | No | Yes (purpose-built) |
| OSI layers inspected | L3–L4 | L3–L7 | L3–L7 |
| CLI mode | IOS | IOS | ASA OS (similar but different) |

---

## OSI Summary Map — CLI to Layer

| CLI Section | Commands (examples) | OSI Layer(s) |
|---|---|---|
| Speed/Duplex | `speed`, `duplex`, `no shutdown` | **L1** Physical |
| VLANs & Trunking | `switchport`, `vlan`, `dot1q` | **L2** Data Link |
| STP | `spanning-tree`, BPDUs | **L2** Data Link |
| EtherChannel | `channel-group`, `port-channel` | **L1–L2** |
| CDP / LLDP | `cdp run`, `lldp run` | **L2** Data Link |
| Port Security | `port-security`, sticky MAC | **L2** Data Link |
| IP Addressing (SVI/subif) | `ip address` | **L3** Network |
| Static & OSPF Routing | `ip route`, `router ospf` | **L3** Network |
| ACLs (standard) | `access-list`, source IP match | **L3** Network |
| NAT | `ip nat inside/outside` | **L3** Network |
| ACLs (extended) | `eq 23`, TCP/UDP port match | **L3–L4** |
| PAT | `ip nat … overload` | **L3–L4** |
| DHCP relay | `ip helper-address` | **L3** (relays L7) |
| VTY / Console lines | `line vty`, `exec-timeout` | **L5** Session |
| SSH / Telnet | `transport input ssh`, `crypto key` | **L6–L7** |
| DHCP server | `ip dhcp pool` | **L7** Application |
| NTP | `ntp server` | **L7** Application |
| ASA interface / nameif | `nameif`, `security-level`, `ip address` | **L3** Network |
| ASA NAT / PAT | `nat (inside,outside) dynamic interface` | **L3–L4** |
| ASA ACLs | `access-list … extended`, `access-group` | **L3–L4** |
| ASA App Inspection | `inspect http`, `inspect dns` (MPF) | **L7** Application |
| ASA Logging | `logging enable`, `logging host` | **L7** Application |
| ZBF Zones | `zone security`, `zone-member security` | **L3** Network |
| ZBF Policy Maps | `inspect`, `drop log` (class/policy map) | **L3–L7** |

---

## Quick Reference — IOS Mode Navigation

| From | Command | To |
|------|---------|-----|
| User EXEC `>` | `enable` | Privileged EXEC `#` |
| Privileged EXEC `#` | `configure terminal` | Global Config `(config)#` |
| Global Config | `interface <id>` | Interface Config `(config-if)#` |
| Global Config | `line <type> <id>` | Line Config `(config-line)#` |
| Global Config | `vlan <id>` | VLAN Config `(config-vlan)#` |
| Global Config | `router ospf <id>` | Router Config `(config-router)#` |
| Global Config | `ip access-list extended <name>` | ACL Config `(config-ext-nacl)#` |
| Any config sub-mode | `exit` | Back one level |
| Any config sub-mode | `end` or `Ctrl+Z` | Privileged EXEC `#` |
| Privileged EXEC | `disable` | User EXEC `>` |

---

> **Golden rule:** When troubleshooting, work bottom-up through the OSI model.  
> L1 first (is the cable up? right speed?) → L2 (is the VLAN correct? trunk allowed?) → L3 (IP address? route exists?) → L4 (ACL blocking a port?) → L7 (DHCP/SSH/NTP responding?)  
> `show interfaces` → `show vlan` → `show ip route` → `show access-lists` → `show ip dhcp binding`  
>  
> **For firewall troubleshooting** add these steps after L4:  
> ASA: `show conn` (is the stateful session being created?) → `show xlate` (is NAT translating correctly?) → `show access-list` (is an ACL dropping it?) → `packet-tracer input <iface> tcp <src> <sport> <dst> <dport>` (simulate the packet end-to-end)  
> ZBF: `show zone-pair security` → `show policy-map type inspect zone-pair` (hit counts show which class is matching)

---

## 23. Privileged EXEC Commands — Complete Reference

> These commands are available after typing `enable` (the `Router#` prompt).  
> They are **not** configuration commands — they read state, test connectivity, manage files, and control the device.  
> The purpose of the entire Cisco CLI is to **configure and manage switches, routers, and firewalls** — this is the operational layer you work from before entering `configure terminal`.

---

### Why you got errors

```
Router#/
% Unknown command or computer name, or unable to find computer address
```
The router has no DNS lookup disabled, so it tried to resolve `/` as a hostname. Fix:
```
Router(config)# no ip domain-lookup
```

```
Router#clock
% Incomplete command.
```
`clock` and `auto` are root commands that need a **subcommand**. Type `clock ?` or `auto ?` to see what comes next. Never type a root keyword alone.

---

### How to get help at any point

```
Router# ?                  ! list ALL exec commands
Router# cl?                ! which commands start with "cl"
Router# clock ?            ! what subcommands does clock take
Router# clock set ?        ! what arguments does clock set take
```
The `?` key is your best tool. You can press it after any partial command — IOS always tells you what is valid next.

---

### Every Exec Command — Explained

---

#### `enable` — Enter Privileged EXEC mode
```
Router> enable
Password: ****
Router#
```
Moves from User EXEC (`>`) to Privileged EXEC (`#`). Everything below requires `#`.

---

#### `disable` — Return to User EXEC mode
```
Router# disable
Router>
```
Drops privileges back to User EXEC. Use when you want to restrict what someone can do on a shared console.

---

#### `configure terminal` — Enter Global Configuration mode
```
Router# configure terminal
Router(config)#
```
Opens the configuration mode where you change the device's running config. All the `ip route`, `vlan`, `interface` commands live here.

---

#### `exit` / `logout` — Exit the current mode or session
```
Router# exit           ! exit privileged EXEC (back to User EXEC or end session)
Router# logout         ! explicitly log out of the session
```
In a config sub-mode, `exit` goes back one level. In privileged EXEC, `exit` ends the session.

---

#### `clock` — Manage the system clock
```
# View current time
Router# show clock

# Set the clock manually (privileged EXEC command)
Router# clock set HH:MM:SS DD MONTH YYYY

# Examples
Router# clock set 09:30:00 28 December 2026
Router# clock set 14:00:00 1 January 2027

# Set timezone in config mode
Router(config)# clock timezone EST -5
Router(config)# clock summer-time EDT recurring
```
> `clock` alone gives `% Incomplete command` because it needs a subcommand (`set`).  
> Use `clock ?` to see options.

---

#### `ping` — Test L3 reachability (ICMP echo)
```
# Basic ping
Router# ping 10.10.10.1

# Ping with options (extended ping — press Enter when asked for defaults)
Router# ping
Protocol [ip]:
Target IP address: 10.10.10.1
Repeat count [5]: 10
Datagram size [100]: 1500
Timeout in seconds [2]: 5
Extended commands [n]:

# Ping from a specific source interface/IP
Router# ping 10.20.20.1 source gigabitethernet 0/0.10

# Ping a hostname
Router# ping www.google.com
```
Five `!` = all success. `.` = timeout. `U` = unreachable. `?` = unknown.  
**OSI: L3** — ICMP operates at the Network layer.

---

#### `traceroute` — Show hop-by-hop L3 path
```
Router# traceroute 8.8.8.8
Router# traceroute 10.20.20.10 source gigabitethernet 0/0.10
```
Each line shows one hop (router) with its IP and round-trip time. `*` means no reply (firewall blocking ICMP TTL-exceeded).  
**OSI: L3** — uses ICMP TTL manipulation.

---

#### `show` — Display device state (most used command family)
```
# System
Router# show version            ! IOS version, uptime, RAM, flash, licence
Router# show running-config     ! current config in RAM (what is active right now)
Router# show startup-config     ! config saved in NVRAM (loaded on next reload)
Router# show clock              ! current date and time
Router# show users              ! who is logged in and on which line
Router# show history            ! your recent commands

# Interfaces
Router# show interfaces                      ! all interfaces — counters, errors, speed
Router# show interfaces gigabitethernet 0/0  ! one interface in detail
Router# show interfaces status               ! one-line up/down per port (switch)
Router# show ip interface brief              ! IP address + status, one line per interface

# Layer 2 (switch)
Router# show vlan brief
Router# show interfaces trunk
Router# show mac address-table
Router# show spanning-tree
Router# show etherchannel summary
Router# show cdp neighbors detail

# Layer 3 (router)
Router# show ip route
Router# show ip ospf neighbor
Router# show ip nat translations
Router# show access-lists
Router# show ip dhcp binding

# Security / management
Router# show ip ssh
Router# show ssh
Router# show ntp associations
Router# show port-security
```

---

#### `debug` — Live real-time output of a process
```
Router# debug ip routing          ! shows routing table changes as they happen
Router# debug ip ospf events      ! OSPF hello / adjacency events
Router# debug ip dhcp server events
Router# debug spanning-tree events
Router# debug ip icmp             ! shows every ping packet the router processes

# ALWAYS turn off when done — debug output floods the console and hurts performance
Router# undebug all
Router# no debug all              ! same thing
```
> **Warning:** Never run `debug all` on a production device — it will crash it under load.  
> Always use specific debug commands, and always `undebug all` when finished.

---

#### `clear` — Reset counters or tables
```
Router# clear counters                     ! reset interface error counters to zero
Router# clear counters gigabitethernet 0/0 ! reset one interface
Router# clear ip route *                   ! flush the entire routing table (use carefully!)
Router# clear ip ospf process              ! restart OSPF — re-establish all adjacencies
Router# clear ip nat translation *         ! remove all active NAT translation entries
Router# clear ip dhcp binding *            ! release all DHCP leases
Router# clear spanning-tree detected-protocols ! force STP to re-detect protocol version
Router# clear arp-cache                    ! flush the ARP table (L2→L3 mappings)
Router# clear line vty 0                   ! disconnect a user from VTY line 0
```
> `clear` commands change **live state** but do not modify the config. They are diagnostic tools.

---

#### `copy` — Copy configuration or files
```
# Save running config to NVRAM (most common use)
Router# copy running-config startup-config

# Back up config to a TFTP server
Router# copy running-config tftp:
  Address or name of remote host? 192.168.1.100
  Destination filename? Router-backup.cfg

# Restore config from TFTP
Router# copy tftp: running-config
  Address or name of remote host? 192.168.1.100
  Source filename? Router-backup.cfg

# Copy IOS image from TFTP to flash (IOS upgrade)
Router# copy tftp: flash:
  Address or name of remote host? 192.168.1.100
  Source filename? c2900-universalk9-mz.SPA.157-3.M4a.bin

# Copy running config to a USB drive
Router# copy running-config usbflash0:Router-backup.cfg
```

---

#### `erase` — Erase a filesystem or file
```
# Erase startup config (factory reset the config — does NOT delete IOS)
Router# erase startup-config

# Erase the entire flash filesystem (DELETES IOS — do not do this unless replacing IOS)
Router# erase flash:
```
> `erase startup-config` + `reload` = factory reset the device config.

---

#### `delete` — Delete a specific file
```
Router# delete flash:old-ios-image.bin
Router# delete nvram:startup-config     ! alternative to erase startup-config
```
IOS asks for confirmation before deleting. Press Enter to confirm or `n` to cancel.

---

#### `dir` — List files on a filesystem
```
Router# dir                   ! list files on the default filesystem (usually flash:)
Router# dir flash:            ! list IOS image, config files, etc.
Router# dir nvram:            ! startup config, private config
Router# dir usbflash0:        ! USB drive contents
```
Shows filename, size, and date. Use this to verify an IOS image exists before reloading.

---

#### `more` — Display a file's contents one screen at a time
```
Router# more flash:Router-backup.cfg     ! view a backed-up config file
Router# more nvram:startup-config        ! read the startup config file directly
```
Press `Space` to advance a page, `Enter` for one line, `q` to quit.

---

#### `mkdir` — Create a directory on a filesystem
```
Router# mkdir flash:configs
Router# mkdir flash:backups
```
Used to organise files on flash, especially when managing multiple IOS images or config backups.

---

#### `reload` — Restart the device
```
Router# reload                     ! reboot now (asks for confirmation)
Router# reload in 30               ! reboot in 30 minutes
Router# reload at 23:00 28 Dec     ! reboot at a scheduled time
Router# reload cancel              ! cancel a scheduled reload
```
> Always `copy running-config startup-config` before reloading — unsaved changes in RAM are lost.

---

#### `connect` — Open a terminal connection to another device
```
Router# connect 192.168.1.20        ! Telnet to another device (defaults to port 23)
Router# connect 192.168.1.20 22     ! connect on port 22 (SSH — use 'ssh' command instead)
```
Less common than `ssh`. Mostly used for reverse Telnet to console servers.

---

#### `disconnect` — End an existing connection
```
Router# disconnect 1       ! disconnect session number 1
Router# disconnect 2
```
First use `show users` to see active session numbers, then disconnect the one you want to close.

---

#### `<1-99>` — Resume a suspended session
```
Router# show users          ! see active sessions and their numbers
Router# 1                   ! resume session 1 (you suspended with Ctrl+Shift+6 then x)
```
When you Telnet/SSH from one device to another and press `Ctrl+Shift+6` then `x`, you get back to the source device but the session stays open. Type its number to resume it.

---

#### `auto` — Exec-level automation (Smart Install / Auto Smartports)
```
Router# auto ?              ! see available subcommands
Router# auto smartports     ! enable auto SmartPorts macro matching
```
> `auto` alone gives `% Incomplete command`. It is rarely used in CCNA labs.  
> In production it relates to Smart Install and Zero-Touch Provisioning (ZTP).

---

#### `license` — Smart Licensing management
```
Router# license ?
Router# show license                   ! current licence state
Router# show license feature           ! which technology packages are active
Router# license boot module c2900 technology-package securityk9   ! activate security licence
Router# license save flash:all-licences.lic   ! back up licence to flash
```
Cisco IOS 15.x and later uses licensing to unlock features (IP Base, Security, Data). The `license` command manages this. Requires a reload after activation.

---

#### `no` (in Exec mode) — Disable debugging
```
Router# no debug all           ! turn off all active debugs (same as undebug all)
Router# no debug ip routing    ! turn off one specific debug
```
In **config mode**, `no` removes a configuration line. In **exec mode**, `no debug` is its only common use.

---

### Exec Command Summary Table

| Command | What it does | OSI Layer |
|---|---|---|
| `enable` / `disable` | Enter / leave privileged mode | L5–L7 management |
| `configure terminal` | Enter config mode | — |
| `exit` / `logout` | Leave mode or session | L5 session |
| `clock set` | Set system time | L7 (NTP app layer) |
| `ping` | ICMP echo test | **L3** |
| `traceroute` | Hop-by-hop path | **L3** |
| `show …` | Read device state | all layers |
| `debug …` | Live process output | all layers |
| `clear …` | Reset counters/tables | all layers |
| `copy …` | Copy files / save config | L7 (TFTP) |
| `erase` | Wipe startup config or flash | — |
| `delete` | Delete a specific file | — |
| `dir` | List filesystem contents | — |
| `more` | View a file | — |
| `mkdir` | Create a directory | — |
| `reload` | Reboot the device | — |
| `connect` | Telnet to another device | L7 Telnet |
| `disconnect` | End a Telnet session | L5 session |
| `<1-99>` | Resume suspended session | L5 session |
| `auto` | Automation / SmartPorts | — |
| `license` | Manage IOS licences | — |
| `no debug` | Turn off debug output | — |

---

> **Mental model:** Think of Privileged EXEC (`#`) as your **read and test** workspace.  
> `show` reads. `ping`/`traceroute` tests. `debug` watches. `clear` resets.  
> When you need to **change** something, drop into `configure terminal`.  
> When you need to **save** your changes, run `copy running-config startup-config`.
