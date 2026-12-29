# Cisco IOS CLI Reference — Mode by Mode, OSI Layer by Layer

---

## router> = User EXEC Mode
> Read-only. Limited commands. No config changes allowed.

```
exec commands:
<1-99>        session number to resume
connect       open a terminal connection
disable       turn off privileged commands
disconnect    disconnect an existing network connection
enable        turn on privileged commands          ← this takes you to router#
exit          exit from the exec
logout        exit from the exec
ping          send echo messages
resume        resume an active network connection
show          show running system information
ssh           open a secure shell client connection
telnet        open a telnet connection
terminal      set terminal line parameters
traceroute    trace route to destination
```

---

## router# = Privileged EXEC Mode
> Full read access + ability to run diagnostics, copy files, reload, and enter global config.
> Enter from User EXEC with: `enable`
> Drop back with: `disable`

```
exec commands:
<1-99>              session number to resume
auto                exec level automation
clear               reset functions (clear counters, clear arp, clear line, etc.)
clock               manage the system clock
configure           enter configuration mode                 ← configure terminal = global config
connect             open a terminal connection
copy                copy from one file to another            ← copy run start, copy tftp flash
crypto              encryption-related commands
debug               activate debugging output               ← use carefully in production
delete              delete a file from flash
dir                 list files in flash / disk
disable             turn off privileged commands
disconnect          disconnect an existing network connection
enable              turn on privileged commands (re-enter if timed out)
erase               erase a filesystem                      ← erase startup-config
exit                exit from the exec
logout              exit from the exec
mkdir               create a directory in flash
more                display the contents of a file
no                  negate a command (used with debug, etc.)
ping                send ICMP echo messages
pwd                 display current working directory
reload              halt and perform a cold restart
rename              rename a file
resume              resume an active network connection
rmdir               remove a directory
send                send a message to other tty lines
setup               run the setup command facility
show                show running system information          ← most used — see full list below
ssh                 open a secure shell client connection
telnet              open a telnet connection
terminal            set terminal line parameters
test                test subsystems, memory, and interfaces
traceroute          trace route to destination
undebug             disable debugging functions              ← undebug all  = turn off everything
verify              verify the checksum of a file in flash
write               write running config to memory / file   ← write memory = save config
```

---

## router(config)# = Global Configuration Mode
> Enter from Privileged EXEC with: `configure terminal` (shorthand: `conf t`)
> Return to Privileged EXEC with: `end` or `Ctrl+Z`

```
key commands:
hostname          set the device name
enable secret     set encrypted privileged password
no ip domain-lookup    stop CLI treating typos as hostnames
banner motd       set a login warning message
service password-encryption   encrypt all plaintext passwords
ip route          add a static route
router ospf / eigrp / bgp     enter a routing protocol sub-mode
interface <id>    enter interface configuration sub-mode
line console/vty  enter line configuration sub-mode
vlan <id>         enter VLAN configuration sub-mode
access-list       create a numbered ACL
ip access-list    create a named ACL
ip dhcp pool      create a DHCP address pool
ip nat inside source   configure NAT/PAT
crypto key generate rsa    generate SSH encryption keys
ntp server        configure NTP time source
snmp-server       configure SNMP
```

---

## Sub-modes inside Global Config

| Sub-mode | Enter with | Prompt |
|---|---|---|
| Interface | `interface gigabitethernet 0/0` | `(config-if)#` |
| Sub-interface | `interface gigabitethernet 0/0.10` | `(config-subif)#` |
| VLAN | `vlan 10` | `(config-vlan)#` |
| Line | `line vty 0 4` | `(config-line)#` |
| Router (OSPF/EIGRP/BGP) | `router ospf 1` | `(config-router)#` |
| Named ACL | `ip access-list extended NAME` | `(config-ext-nacl)#` |
| DHCP Pool | `ip dhcp pool NAME` | `(dhcp-config)#` |
| Route Map | `route-map NAME permit 10` | `(config-route-map)#` |
| Policy Map (QoS) | `policy-map NAME` | `(config-pmap)#` |
| Class Map (QoS) | `class-map NAME` | `(config-cmap)#` |

---

---

# OSI Model — All 7 Layers with CLI Commands

> **Read bottom-up for troubleshooting. Read top-down for understanding data flow.**
> Every CLI command you type maps to one or more of these layers.

---

## Layer 1 — Physical
**What it does:** Transmits raw bits over a medium — cables, signals, voltage levels, light pulses.
**Device:** Hub, cable, NIC, transceiver.
**PDU:** Bit.

```
# Bring an interface up (activate the transceiver)
Router(config)# interface fastethernet 0/1
Router(config-if)# no shutdown              ← L1: powers on the port

# Set speed (signal rate)
Router(config-if)# speed 100               ← L1: 10 | 100 | 1000 | auto (Mbps)

# Set duplex (direction of transmission)
Router(config-if)# duplex full             ← L1: full = both directions simultaneously
                                                   half = one direction at a time (old hubs)
Router(config-if)# exit

# Verification commands
Router# show interfaces fastethernet 0/1   ← L1: speed, duplex, input errors, CRC, runts, giants
Router# show interfaces status             ← L1: one-line up/down per port with speed/duplex

# Common L1 error counters to watch:
# input errors  = total bad frames received
# CRC           = frame arrived with corrupt data (cable problem or duplex mismatch)
# runts         = frames shorter than 64 bytes (duplex mismatch or collision)
# giants        = frames longer than 1518 bytes
# output drops  = transmit queue overflowed (congestion or speed mismatch)
```

**L1 troubleshooting:** Is the cable plugged in? Right port? Is `no shutdown` applied?
Seeing CRC/runts? Check duplex — one side `auto`, other side hard-coded = mismatch.

---

## Layer 2 — Data Link
**What it does:** Frames bits into structured units, identifies devices by MAC address, controls access to the medium (CSMA/CD), and carries frames hop-to-hop within the same network segment.
**Device:** Switch, bridge, WAP.
**PDU:** Frame.
**Key protocols:** Ethernet, 802.1Q, STP, LACP, CDP, LLDP, PPP, ARP (L2/L3 boundary).

```
# --- VLAN creation and port assignment ---
SW1(config)# vlan 10
SW1(config-vlan)# name SALES
SW1(config-vlan)# exit

SW1(config)# interface fastethernet 0/1
SW1(config-if)# switchport mode access        ← L2: port belongs to one VLAN, no tag
SW1(config-if)# switchport access vlan 10     ← L2: assign this port to VLAN 10
SW1(config-if)# exit

# --- Trunk link (carry multiple VLANs over one cable) ---
SW1(config)# interface gigabitethernet 0/1
SW1(config-if)# switchport trunk encapsulation dot1q   ← L2: 802.1Q tagging standard
SW1(config-if)# switchport mode trunk                  ← L2: port carries tagged frames
SW1(config-if)# switchport trunk allowed vlan 10,20,30 ← L2: which VLANs are allowed
SW1(config-if)# switchport trunk native vlan 99        ← L2: untagged VLAN on this trunk
SW1(config-if)# exit

# --- Spanning Tree Protocol (prevents L2 loops) ---
SW1(config)# spanning-tree vlan 10 root primary        ← L2: win the BID election
SW1(config)# spanning-tree vlan 10 priority 4096
SW1(config)# interface fastethernet 0/1
SW1(config-if)# spanning-tree portfast                 ← L2: skip listening/learning on access port
SW1(config-if)# spanning-tree bpduguard enable         ← L2: shut port if BPDU arrives here

# --- EtherChannel (bundle physical links into one logical link) ---
SW1(config)# interface range gigabitethernet 0/1 - 2
SW1(config-if-range)# channel-group 1 mode active      ← L2: LACP negotiation
SW1(config-if-range)# exit
SW1(config)# interface port-channel 1
SW1(config-if)# switchport mode trunk
SW1(config-if)# exit

# --- Port Security (control which MAC addresses are allowed) ---
SW1(config)# interface fastethernet 0/2
SW1(config-if)# switchport mode access
SW1(config-if)# switchport port-security
SW1(config-if)# switchport port-security maximum 1
SW1(config-if)# switchport port-security mac-address sticky   ← L2: learn and lock first MAC
SW1(config-if)# switchport port-security violation shutdown
SW1(config-if)# exit

# --- CDP / LLDP (discover directly connected neighbours at L2) ---
SW1# show cdp neighbors                   ← L2: local device, remote device, interface, platform
SW1(config)# lldp run                     ← L2: open standard (non-Cisco devices)

# Verification commands
SW1# show vlan brief                      ← L2: VLAN IDs, names, assigned ports
SW1# show interfaces trunk                ← L2: trunk ports, encapsulation, allowed VLANs
SW1# show mac address-table              ← L2: learned MAC → port mappings (the forwarding table)
SW1# show mac address-table vlan 10
SW1# show spanning-tree                   ← L2: root bridge, port roles (Root/Desg/Altn), states
SW1# show etherchannel summary            ← L2: bonded ports, protocol (LACP/PAgP), state
SW1# show port-security                   ← L2: secured ports, violation counts
SW1# show interfaces gigabitethernet 0/1 switchport   ← L2: mode, VLAN membership, trunking detail
```

**L2 troubleshooting:** Wrong VLAN? Port in access but should be trunk? Native VLAN mismatch? STP blocking the uplink you expected to be forwarding?

---

## Layer 3 — Network
**What it does:** Addresses packets with logical (IP) addresses, routes them between networks, and handles fragmentation. Devices make hop-by-hop forwarding decisions based on the destination IP.
**Device:** Router, L3 switch, firewall.
**PDU:** Packet.
**Key protocols:** IPv4, IPv6, ICMP, ARP (L2/L3 boundary), OSPF, EIGRP, BGP, RIP.

```
# --- IP addressing on a router interface ---
R1(config)# interface gigabitethernet 0/0
R1(config-if)# ip address 10.10.10.1 255.255.255.0   ← L3: assign logical address
R1(config-if)# no shutdown
R1(config-if)# exit

# --- IP addressing on a switch (SVI = management IP) ---
SW1(config)# interface vlan 1
SW1(config-if)# ip address 192.168.1.10 255.255.255.0
SW1(config-if)# no shutdown
SW1(config-if)# exit
SW1(config)# ip default-gateway 192.168.1.1          ← L3: where to send off-subnet packets

# --- Router-on-a-Stick (inter-VLAN routing via subinterfaces) ---
R1(config)# interface gigabitethernet 0/0.10
R1(config-subif)# encapsulation dot1q 10              ← L2 tag decoded here
R1(config-subif)# ip address 10.10.10.1 255.255.255.0 ← L3 gateway for VLAN 10
R1(config-subif)# exit

# --- Layer 3 switch routing ---
SW1(config)# ip routing                              ← enables the L3 routing engine on the switch
SW1(config)# interface vlan 10
SW1(config-if)# ip address 10.10.10.1 255.255.255.0
SW1(config-if)# no shutdown
SW1(config-if)# exit

# --- Static routing ---
R1(config)# ip route 192.168.2.0 255.255.255.0 10.0.0.2    ← L3: next-hop IP
R1(config)# ip route 0.0.0.0 0.0.0.0 203.0.113.1           ← L3: default route

# --- OSPF (dynamic L3 routing) ---
R1(config)# router ospf 1
R1(config-router)# router-id 1.1.1.1
R1(config-router)# network 10.10.10.0 0.0.0.255 area 0
R1(config-router)# passive-interface gigabitethernet 0/0.10
R1(config-router)# exit

# --- Standard ACL (filter by source IP only — L3) ---
R1(config)# access-list 10 permit 10.10.10.0 0.0.0.255
R1(config)# interface gigabitethernet 0/0.20
R1(config-if)# ip access-group 10 in
R1(config-if)# exit

# --- NAT (rewrite L3 source IP) ---
R1(config)# ip nat inside source list 1 interface gigabitethernet 0/1 overload
R1(config)# interface gigabitethernet 0/0
R1(config-if)# ip nat inside
R1(config-if)# exit
R1(config)# interface gigabitethernet 0/1
R1(config-if)# ip nat outside
R1(config-if)# exit

# Verification commands
R1# show ip interface brief             ← L3: IP address and line/protocol status per interface
R1# show ip route                       ← L3: routing table (C=connected S=static O=OSPF D=EIGRP B=BGP)
R1# show ip route static
R1# show ip route ospf
R1# show ip ospf neighbor              ← L3: OSPF adjacencies
R1# show ip ospf database              ← L3: link-state database
R1# show ip nat translations           ← L3: active address mappings
R1# show access-lists                  ← L3/L4: ACL entries and hit counts
R1# ping 10.20.20.10                   ← L3: ICMP reachability test
R1# traceroute 10.20.20.10             ← L3: hop-by-hop path to destination
```

**L3 troubleshooting:** No route in `show ip route`? SVI `no shutdown` missing? Subnet mask wrong? OSPF neighbour not forming (area mismatch? passive interface on wrong port?)?

---

## Layer 4 — Transport
**What it does:** Provides end-to-end communication between processes on two hosts. TCP adds reliability (handshake, retransmits, ordering). UDP is connectionless and fast.
**PDU:** Segment (TCP) / Datagram (UDP).
**Key protocols:** TCP (port-based), UDP (port-based).

> There is no Cisco CLI command that "configures TCP/UDP" directly — L4 is handled by the operating system of end devices.
> On Cisco devices, you work with L4 by **filtering it (ACLs)**, **translating it (PAT)**, or **prioritising it (QoS)**.

```
# --- Extended ACL (match source IP + destination IP + L4 protocol + port) ---
R1(config)# ip access-list extended BLOCK_TELNET
R1(config-ext-nacl)# deny   tcp any any eq 23       ← L4: block TCP port 23 (Telnet)
R1(config-ext-nacl)# deny   tcp any any eq 23       ← L4: Telnet uses TCP
R1(config-ext-nacl)# permit tcp any any eq 22       ← L4: allow SSH (TCP port 22)
R1(config-ext-nacl)# permit tcp any any eq 443      ← L4: allow HTTPS (TCP port 443)
R1(config-ext-nacl)# permit udp any any eq 53       ← L4: allow DNS (UDP port 53)
R1(config-ext-nacl)# permit ip  any any             ← L3: allow all other IP
R1(config-ext-nacl)# exit

# Apply to interface
R1(config)# interface gigabitethernet 0/1
R1(config-if)# ip access-group BLOCK_TELNET in
R1(config-if)# exit

# --- PAT (Port Address Translation) also modifies L4 source port ---
# Same command as NAT overload — the "overload" keyword activates L4 port tracking:
R1(config)# ip nat inside source list 1 interface gigabitethernet 0/1 overload

# --- QoS: match traffic by L4 port ---
R1(config)# class-map match-all CM_VOIP_SIP
R1(config-cmap)# match protocol sip                 ← L4/L7: SIP signalling (UDP 5060)
R1(config-cmap)# exit

# Common L4 port numbers to know:
# TCP 20/21 = FTP (data/control)       TCP 22  = SSH
# TCP 23    = Telnet                   TCP 25  = SMTP
# TCP 53    = DNS (also UDP 53)        TCP 80  = HTTP
# TCP 110   = POP3                     TCP 143 = IMAP
# TCP 443   = HTTPS                    UDP 67/68 = DHCP
# UDP 69    = TFTP                     UDP 123 = NTP
# UDP 161   = SNMP queries             UDP 162 = SNMP traps
# TCP 179   = BGP                      TCP 646 = LDP (MPLS)

# Verification commands
R1# show ip nat translations   ← L3+L4: PAT entries show translated ports
R1# show access-lists          ← L3+L4: hit counts on each ACL line
```

**L4 troubleshooting:** Extended ACL blocking a port? `show access-lists` and look for hit counts on a deny line. PAT not working? Check `show ip nat translations` — if the entry is there, the translation is happening.

---

## Layer 5 — Session
**What it does:** Establishes, manages, and terminates sessions (dialogues) between applications on two machines. On Cisco devices this maps to console and VTY line management.
**PDU:** Data.
**Key concepts:** Session setup/teardown, synchronisation, checkpointing.

```
# --- Console line (physical direct connection — L1 wire → L5 session) ---
Router(config)# line console 0
Router(config-line)# password console123
Router(config-line)# login                          ← L5: require auth to open session
Router(config-line)# exec-timeout 5 0               ← L5: idle session tears down after 5 min
Router(config-line)# exit

# --- VTY lines (remote sessions — Telnet/SSH → L5 session) ---
Router(config)# line vty 0 4                        ← 5 simultaneous remote sessions (0–4)
Router(config-line)# password vty123
Router(config-line)# login
Router(config-line)# transport input ssh            ← L7 protocol that creates this L5 session
Router(config-line)# exec-timeout 10 0             ← L5: kill idle session after 10 min
Router(config-line)# exit

# --- Login local (use local username database instead of line password) ---
Router(config)# username admin privilege 15 secret adminpass
Router(config)# line vty 0 4
Router(config-line)# login local
Router(config-line)# exit

# Verification commands
Router# show users              ← L5: who is currently connected, via which line
Router# show line               ← L5: all lines (con, vty), their status, and timeout settings
Router# show line vty 0         ← L5: detail for one VTY line
```

**L5 troubleshooting:** Can't SSH in? Check `show users` — is the VTY busy (all 5 sessions used)? Exec-timeout too short? `transport input` blocking your protocol?

---

## Layer 6 — Presentation
**What it does:** Handles data encoding, encryption, and compression so both sides agree on how to interpret the payload. On Cisco devices this layer is most visible in SSH key generation and password encryption.
**PDU:** Data.
**Key concepts:** Encryption (AES, RSA), encoding (ASCII, Unicode), compression.

```
# --- Encrypt all plaintext passwords in the config (encoding at L6) ---
Router(config)# service password-encryption        ← L6: applies Type 7 Vigenère cipher to passwords

# --- RSA key pair for SSH (L6 encryption material) ---
Router(config)# ip domain-name lab.local           ← required for key generation
Router(config)# crypto key generate rsa modulus 2048
# modulus 2048 = key length in bits (use 2048 minimum; 4096 for high-security)

# --- Lock SSH to version 2 (uses stronger encryption than v1) ---
Router(config)# ip ssh version 2

# --- Enable secret (Type 5 MD5 hash — stronger than 'enable password') ---
Router(config)# enable secret cisco123             ← L6: stored as MD5 hash, not plaintext

# --- Username with Type 9 scrypt hash (IOS 15.3+, strongest) ---
Router(config)# username admin algorithm-type scrypt secret adminpass

# Verification commands
Router# show ip ssh             ← L6+L7: SSH version, encryption algorithms negotiated
Router# show crypto key mypubkey rsa    ← L6: view the generated RSA public key
```

**L6 troubleshooting:** SSH failing with "no host key"? Run `crypto key generate rsa modulus 2048`. SSH connecting but passwords not working? Make sure `login local` is set and the username exists.

---

## Layer 7 — Application
**What it does:** Provides network services directly to end-user applications. This is where protocols like HTTP, DNS, DHCP, SMTP, SSH, Telnet, SNMP, NTP, FTP, and TFTP live.
**PDU:** Data.
**Key protocols on Cisco devices:** SSH (management), Telnet (management, insecure), DHCP (IP assignment), NTP (time sync), SNMP (monitoring), TFTP (config backup), Syslog (logging), DNS.

```
# --- SSH (remote management — most important L7 protocol for CLI access) ---
# (Keys already generated at L6 — these complete the L7 config)
Router(config)# ip ssh version 2
Router(config)# ip ssh time-out 60                 ← L7: SSH auth must complete within 60s
Router(config)# ip ssh authentication-retries 3    ← L7: max failed attempts before disconnect
Router(config)# line vty 0 4
Router(config-line)# transport input ssh
Router(config-line)# login local
Router(config-line)# exit

# --- DHCP server (assigns L3 IP config to L7 client requests) ---
Router(config)# ip dhcp excluded-address 10.10.10.1 10.10.10.10
Router(config)# ip dhcp pool VLAN10_POOL
Router(dhcp-config)# network 10.10.10.0 255.255.255.0
Router(dhcp-config)# default-router 10.10.10.1
Router(dhcp-config)# dns-server 8.8.8.8            ← L7: DNS server address given to clients
Router(dhcp-config)# lease 7                       ← L7: IP lease duration in days
Router(dhcp-config)# exit

# --- DHCP relay (forward DHCP broadcasts across L3 boundary) ---
SW1(config)# interface vlan 10
SW1(config-if)# ip helper-address 10.30.30.100     ← L3 operation that relays L7 DHCP
SW1(config-if)# exit

# --- NTP (network time synchronisation) ---
Router(config)# ntp server 216.239.35.0            ← L7: sync clock to this NTP server
Router(config)# ntp server 216.239.35.4 prefer
Router(config)# clock timezone EST -5

# --- SNMP (network monitoring — NMS polls device stats) ---
Router(config)# snmp-server community public RO    ← L7: community = password for SNMP queries
Router(config)# snmp-server location "Server Room"
Router(config)# snmp-server contact "admin@corp.local"
Router(config)# snmp-server host 10.10.10.200 version 2c public
Router(config)# snmp-server enable traps snmp linkdown linkup

# --- Syslog (send log messages to a central server) ---
Router(config)# logging 10.10.10.100               ← L7: syslog server IP
Router(config)# logging trap informational         ← L7: severity level to send (0=emergencies … 7=debug)
Router(config)# logging source-interface loopback0
Router(config)# service timestamps log datetime msec   ← timestamps on every log message

# --- TFTP backup (copy config to a server) ---
Router# copy running-config tftp:                  ← L7: TFTP over UDP 69
  Address or name of remote host? 192.168.1.100
  Destination filename? router-backup.cfg

# --- DNS (resolve hostnames — usually just disable on routers) ---
Router(config)# no ip domain-lookup               ← L7: stop CLI treating typos as DNS queries
Router(config)# ip name-server 8.8.8.8            ← L7: set DNS server if you DO want resolution

# Verification commands
Router# show ip ssh                 ← L7: SSH version, timeout, retries, active sessions
Router# show ssh                    ← L7: active SSH connections
Router# show ip dhcp pool           ← L7: pool name, utilisation, available addresses
Router# show ip dhcp binding        ← L7+L2+L3: MAC (L2) → IP (L3) → lease time (L7)
Router# show ip dhcp conflict       ← L7: IPs that caused a conflict during assignment
Router# show ntp status             ← L7: sync state, stratum level, reference source
Router# show ntp associations       ← L7: NTP peers with IP (L3) and sync state
Router# show clock                  ← L7: current date and time
Router# show snmp                   ← L7: SNMP statistics and trap host
Router# show logging                ← L7: current log buffer contents and syslog config
```

**L7 troubleshooting:** DHCP not assigning? Check `show ip dhcp pool` (exhausted?) and `show ip dhcp conflict`. NTP not syncing? `show ntp status` — stratum 16 means no sync. SSH not responding? Check `show ip ssh` exists and VTY has `transport input ssh`.

---

---

# Full OSI Troubleshooting Checklist
> When something is broken, work bottom-up. Each layer depends on all layers below it.

```
Step 1 — L1 Physical
  show interfaces <id>          Look at: line protocol up/down, speed, duplex, CRC errors
  show interfaces status        Quick overview of all ports

Step 2 — L2 Data Link
  show vlan brief               Is the port in the right VLAN?
  show interfaces trunk         Is the trunk up? Is the VLAN in the allowed list?
  show mac address-table        Is the MAC being learned? On the right port?
  show spanning-tree            Is STP blocking the path you need?

Step 3 — L3 Network
  show ip interface brief       Is the interface up? Does it have an IP?
  show ip route                 Is there a route to the destination?
  ping <destination>            Can L3 reach the target?
  traceroute <destination>      Where does the path break?

Step 4 — L4 Transport
  show access-lists             Is an ACL blocking the port you need?
  show ip nat translations      Is PAT translating correctly? (look for the port)

Step 5 — L5 Session
  show users                    Is the VTY busy? Who is connected?
  show line vty 0 4             What is the exec-timeout? What transport is allowed?

Step 6 — L6 Presentation
  show ip ssh                   Is SSH enabled? What version? Are RSA keys present?
  show crypto key mypubkey rsa  Confirm keys exist

Step 7 — L7 Application
  show ip dhcp binding          Did the client get an IP?
  show ntp status               Is time synced?
  show logging                  Any error messages in the log?
  show snmp                     Is the NMS able to poll?
```

---

# OSI Layer Summary Table

| Layer | Name | PDU | Cisco CLI lives here | Key `show` command |
|---|---|---|---|---|
| **L1** | Physical | Bit | `speed`, `duplex`, `no shutdown` | `show interfaces` |
| **L2** | Data Link | Frame | `switchport`, `vlan`, `spanning-tree`, `port-security` | `show vlan brief` |
| **L3** | Network | Packet | `ip address`, `ip route`, `router ospf`, `ip nat` | `show ip route` |
| **L4** | Transport | Segment | `access-list eq <port>`, NAT overload (PAT) | `show access-lists` |
| **L5** | Session | Data | `line vty`, `exec-timeout`, `login` | `show users` |
| **L6** | Presentation | Data | `crypto key`, `service password-encryption`, `enable secret` | `show ip ssh` |
| **L7** | Application | Data | `ip dhcp pool`, `ntp server`, `snmp-server`, `logging` | `show ip dhcp binding` |

---

> **Remember the modes:**
> `Router>` = look only  →  `Router#` = look + manage  →  `Router(config)#` = change everything
>
> **Remember the OSI rule:**
> Fix L1 before worrying about L2. Fix L2 before worrying about L3. Work up the stack.
> `show interfaces` → `show vlan` → `show ip route` → `show access-lists` → `show users` → `show ip ssh` → `show ip dhcp binding`
