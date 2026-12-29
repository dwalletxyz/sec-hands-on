# Day 5 — Ethernet LAN Switching: Complete OSI-Driven Reference

> **Structure:** Each of the 7 OSI layers gets its own chapter covering:
> 1. What this layer means inside a LAN switch
> 2. The theory and domain knowledge
> 3. All relevant CLI commands
> 4. A complete hands-on lab exercise for that layer
>
> Work top-to-bottom. Every layer builds on the one below it.

---

## Lab Topology (used across all 7 layers)

```
                         ┌──────────────┐
                         │     R1       │
                         │  Gi0/0       │  ← ROAS for inter-VLAN routing
                         └──────┬───────┘
                                │ Gi0/0 (trunk — VLANs 10,20,30)
                         ┌──────┴───────┐
                         │    SW1       │  ← Core / Root Bridge
                         │  Gi0/1 Gi0/2 │
                         └──┬───────┬───┘
                   Gi0/1    │       │  Gi0/2
                   ┌────────┘       └────────┐
              ┌────┴─────┐             ┌─────┴────┐
              │   SW2    │             │   SW3    │
              │ Fa0/1-8  │             │ Fa0/1-8  │
              └────┬─────┘             └─────┬────┘
           PC-A   PC-B               PC-C   PC-D
         VLAN10  VLAN10            VLAN20  VLAN30
```

**IP Plan:**

| Device    | Interface     | IP              | VLAN        |
|-----------|---------------|-----------------|-------------|
| R1        | Gi0/0.10      | 10.10.10.1/24   | 10 SALES    |
| R1        | Gi0/0.20      | 10.20.20.1/24   | 20 HR       |
| R1        | Gi0/0.30      | 10.30.30.1/24   | 30 IT       |
| SW1       | VLAN 99 (SVI) | 192.168.99.10/24| 99 MGMT     |
| SW2       | VLAN 99 (SVI) | 192.168.99.20/24| 99 MGMT     |
| SW3       | VLAN 99 (SVI) | 192.168.99.30/24| 99 MGMT     |
| PC-A      | NIC           | 10.10.10.2/24   | 10 SALES    |
| PC-B      | NIC           | 10.10.10.3/24   | 10 SALES    |
| PC-C      | NIC           | 10.20.20.2/24   | 20 HR       |
| PC-D      | NIC           | 10.30.30.2/24   | 30 IT       |

---

---

# OSI LAYER 1 — PHYSICAL

---

## L1 Theory: What the Physical Layer Does in a LAN Switch

Layer 1 is the foundation. It has no concept of addresses, frames, or packets — it only deals with **bits on a wire**: voltage levels, light pulses, electromagnetic signals, and their timing.

Inside a Cisco switch, every physical port contains:
- A **transceiver** — converts electrical signals to bits and back
- A **PHY chip** — handles signal encoding/decoding (e.g. 100BASE-TX, 1000BASE-T)
- An **ASIC** — connects the PHY to the switch fabric

**What goes wrong at L1:**
| Problem | Cause | Symptom in CLI |
|---|---|---|
| Runt | Frame < 64 bytes — collision or duplex mismatch | `Runts` counter increments |
| Giant | Frame > 1518 bytes — MTU misconfiguration | `Giants` counter increments |
| CRC error | Signal corruption on the wire | `CRC` counter increments |
| Input error | General signal decode failure | `Input errors` counter |
| Late collision | Duplex mismatch — full-duplex side sees collision after 64 bytes | `Late collision` counter |
| No carrier | Cable disconnected or broken | `line protocol is down` |

**Key L1 concepts:**
- **Speed** — how fast bits are transmitted: 10 Mbps, 100 Mbps, 1 Gbps, 10 Gbps
- **Duplex** — full (send and receive simultaneously) vs half (one direction at a time)
- **Auto-negotiation** — the switch and device agree on speed and duplex via Fast Link Pulses (FLPs) at link startup. Mismatches happen when one side forces and the other negotiates.
- **`no shutdown`** — enables the port's transceiver. Without this the port is administratively down — no bits flow at all.
- **SFP / GBIC** — small form-factor pluggable transceivers for fibre and copper Gigabit ports

**The Ethernet frame starts at L1 too:** the 7-byte Preamble and 1-byte Start Frame Delimiter (SFD) exist purely to let the receiver synchronise its clock before the actual data arrives. The switch hardware strips these before passing the frame up to L2.

---

## L1 CLI Commands

```
# ── View physical state of all ports ───────────────────────────────────────
SW1# show interfaces status
! Columns:
!   Port    — interface name
!   Name    — description (if set)
!   Status  — connected / notconnect / disabled / err-disabled
!   Vlan    — access VLAN or "trunk"
!   Duplex  — a-full (auto-negotiated full), full, half
!   Speed   — a-100 (auto-negotiated 100Mbps), 100, 1000
!   Type    — 10/100BaseTX, 1000BaseSX, etc.

# ── Detailed interface stats (L1 counters) ──────────────────────────────────
SW1# show interfaces fastethernet 0/1
! Key lines to check:
!   "FastEthernet0/1 is up, line protocol is up"   ← L1 and L2 both healthy
!   "FastEthernet0/1 is up, line protocol is down" ← L1 signal OK, L2 problem
!   "FastEthernet0/1 is down, line protocol is down" ← L1 problem (cable/power)
!   "FastEthernet0/1 is administratively down"     ← shutdown command applied
!
!   Input errors, CRC, Runts, Giants, Throttles ← all L1 signal health
!   Output errors, Collisions, Late collisions   ← L1 transmit problems

# ── Set speed and duplex explicitly ─────────────────────────────────────────
SW1(config)# interface fastethernet 0/1
SW1(config-if)# speed 100          ! 10 | 100 | 1000 | auto
SW1(config-if)# duplex full        ! full | half | auto
SW1(config-if)# description PC-A SALES VLAN10    ! label the port
SW1(config-if)# no shutdown        ! activate the transceiver (L1 up)
SW1(config-if)# exit

# ── Apply to a range of ports ────────────────────────────────────────────────
SW1(config)# interface range fastethernet 0/1 - 24
SW1(config-if-range)# speed 100
SW1(config-if-range)# duplex full
SW1(config-if-range)# no shutdown
SW1(config-if-range)# exit

# ── Uplink ports — Gigabit ───────────────────────────────────────────────────
SW1(config)# interface gigabitethernet 0/1
SW1(config-if)# speed 1000
SW1(config-if)# duplex full
SW1(config-if)# no shutdown
SW1(config-if)# exit

# ── Shut down unused ports (security + L1 housekeeping) ─────────────────────
SW1(config)# interface range fastethernet 0/22 - 24
SW1(config-if-range)# shutdown
SW1(config-if-range)# exit

# ── Reset error counters (clear L1 stats without changing config) ────────────
SW1# clear counters fastethernet 0/1
SW1# clear counters                    ! reset ALL interface counters

# ── Check hardware-level L1 info ─────────────────────────────────────────────
SW1# show controllers fastethernet 0/1
! Shows PHY chip state, register values, internal signal status

# ── Check the full interface one-liner summary ───────────────────────────────
SW1# show ip interface brief
! Status = up/up (L1 up, L2 up), up/down (L1 up, L2 down), down/down, admin down
```

---

## L1 Hands-On Lab

**Goal:** Confirm all physical links are healthy, fix a duplex mismatch, interpret error counters.

**Step 1 — Baseline all ports**
```
SW1# show interfaces status
```
Write down what you see. Every connected port should show:
- Status: `connected`
- Duplex: `a-full` (auto-negotiated full duplex) or `full`
- Speed: `a-100` or `a-1000`

**Step 2 — Inject a duplex mismatch (simulation)**
```
# Force SW2's uplink to half-duplex while SW1 stays on auto (auto will negotiate full)
SW2(config)# interface gigabitethernet 0/1
SW2(config-if)# duplex half
SW2(config-if)# exit
```

**Step 3 — Generate traffic, then read the damage**
```
# Ping continuously between PC-A and PC-B (from VPCS: Ctrl+C to stop)
PC-A> ping 10.10.10.3 -c 100

# While pinging, watch SW2's uplink counters
SW2# show interfaces gigabitethernet 0/1
```
You will see `Late collisions` counting up — the full-duplex side (SW1) sends while SW2 is already transmitting, causing collisions detected after the 64-byte slot time.

**Step 4 — Fix the mismatch**
```
SW2(config)# interface gigabitethernet 0/1
SW2(config-if)# duplex full
SW2(config-if)# speed 1000
SW2(config-if)# exit

SW1(config)# interface gigabitethernet 0/1
SW1(config-if)# duplex full
SW1(config-if)# speed 1000
SW1(config-if)# exit
```

**Step 5 — Verify fix**
```
SW1# clear counters gigabitethernet 0/1
SW2# clear counters gigabitethernet 0/1

# Ping again
PC-A> ping 10.10.10.3 -c 100

SW2# show interfaces gigabitethernet 0/1
! Late collisions should now be 0
! Input errors should be 0 or not increasing
```

**Step 6 — Shut unused ports**
```
SW1(config)# interface range fastethernet 0/22 - 24
SW1(config-if-range)# description UNUSED-SHUTDOWN
SW1(config-if-range)# shutdown
SW1(config-if-range)# exit

SW1# show interfaces status
! fa0/22-24 should show "disabled"
```

**Step 7 — Verify all uplinks are up**
```
SW1# show interfaces gigabitethernet 0/1
SW1# show interfaces gigabitethernet 0/2
! Both should show: "GigabitEthernet0/X is up, line protocol is up"
! 0 input errors, 0 CRC, 0 runts, 0 giants
```

**Expected result:** All active ports show `connected`, no error counters incrementing, unused ports show `disabled`.

---

---

# OSI LAYER 2 — DATA LINK

---

## L2 Theory: What the Data Link Layer Does in a LAN Switch

Layer 2 is where a switch does almost all of its real work. It has two sub-layers:

- **LLC (Logical Link Control)** — handles flow control and error notification between adjacent nodes
- **MAC (Media Access Control)** — handles framing, addressing, and medium access

The PDU at L2 is the **frame**. The switch reads and writes frames — it never looks inside the IP packet (L3) for normal switching.

**Everything a switch does at L2:**

```
1. RECEIVE a frame from a port
2. READ the source MAC → add/refresh entry in CAM table (learning)
3. CHECK the destination MAC:
     a. Known unicast   → forward to that port only
     b. Unknown unicast → flood to all ports in the VLAN except source
     c. Broadcast       → flood to all ports in the VLAN except source
     d. Multicast       → flood (or use IGMP snooping to be selective)
4. CHECK the VLAN tag (802.1Q):
     a. Access port incoming → assign the frame to the port's VLAN internally
     b. Trunk port incoming  → read the 802.1Q VLAN tag
     c. Access port outgoing → strip any VLAN tag, send plain Ethernet
     d. Trunk port outgoing  → add the 802.1Q tag for the frame's VLAN
5. CHECK STP state of the port → if Blocking, discard the frame
```

**The Ethernet frame (what L2 sees):**
```
[ Preamble 7B ][ SFD 1B ][ Dst MAC 6B ][ Src MAC 6B ][ 802.1Q 4B* ][ EtherType 2B ][ Payload 46-1500B ][ FCS 4B ]
```
- **Preamble + SFD** → stripped at L1 before L2 even sees the frame
- **Dst MAC** → used for forwarding decision
- **Src MAC** → used for learning
- **802.1Q tag** → added/stripped by the switch at trunk/access port boundaries
- **FCS** → CRC checked; frame dropped if corrupt

**MAC Address structure:**
```
  00:1A:2B:3C:4D:5E
  ──────── ────────
  OUI      NIC-specific
(vendor)  (assigned by manufacturer)

Bit 0 of byte 1:
  0 = unicast  (normal device)
  1 = multicast (group address: CDP uses 01:00:0C:CC:CC:CC)

FF:FF:FF:FF:FF:FF = broadcast — delivered to all devices on the L2 segment
```

**CAM Table (MAC Address Table):**
- Built dynamically from source MACs of incoming frames
- Each entry: MAC address → port → VLAN → age timer
- Ages out after 300 seconds (default) if no frame seen
- Maximum size depends on hardware (e.g. 2960 supports 8192 entries)

**VLANs at L2:**
- A VLAN is a logical broadcast domain. Frames stay inside their VLAN — a switch never forwards a frame from VLAN 10 to VLAN 20 (that requires a L3 router).
- Stored in `flash:/vlan.dat`
- VLAN 1 = default (all ports belong here unless moved)
- VLAN 1002–1005 = reserved legacy
- Max usable: 4094 (12-bit VLAN ID in 802.1Q tag)

**802.1Q Trunk — the tag field:**
```
[ TPID: 0x8100 (2B) ][ PCP: 3bit ][ DEI: 1bit ][ VID: 12bit ]
   identifies it        priority   drop eligible  VLAN ID (0-4095)
   as 802.1Q
```

**STP at L2** — prevents loops by blocking ports. BPDUs are L2 multicast frames sent to `01:80:C2:00:00:00`. The switch reads them without routing — purely L2.

**EtherChannel at L2** — LACP negotiation frames are L2 PDUs. The resulting port-channel is a logical L2 interface that STP treats as one link.

**Port Security at L2** — inspects the source MAC of every incoming frame and compares it against the allowed list.

**CDP/LLDP at L2** — frames sent to reserved multicast MAC addresses without any IP header.

---

## L2 CLI Commands

```
# ── MAC Address Table ────────────────────────────────────────────────────────
SW1# show mac address-table                      ! all entries: MAC, VLAN, port, type
SW1# show mac address-table dynamic              ! only learned entries
SW1# show mac address-table static               ! only manually configured
SW1# show mac address-table vlan 10              ! only VLAN 10 entries
SW1# show mac address-table address aabb.ccdd.eeff   ! find one specific MAC
SW1# show mac address-table count                ! entries per VLAN + totals

# Manipulate the MAC table
SW1# clear mac address-table dynamic             ! flush all learned entries (forces re-learning)
SW1# clear mac address-table dynamic vlan 10     ! flush one VLAN
SW1(config)# mac address-table aging-time 600    ! change age timer (default 300 sec)
SW1(config)# mac address-table static aabb.ccdd.eeff vlan 10 interface fa0/1  ! pin a MAC

# ── VLAN Database ────────────────────────────────────────────────────────────
SW1(config)# vlan 10
SW1(config-vlan)# name SALES
SW1(config-vlan)# exit

SW1(config)# vlan 20
SW1(config-vlan)# name HR
SW1(config-vlan)# exit

SW1(config)# vlan 30
SW1(config-vlan)# name IT
SW1(config-vlan)# exit

SW1(config)# vlan 99
SW1(config-vlan)# name MANAGEMENT
SW1(config-vlan)# exit

SW1(config)# vlan 100
SW1(config-vlan)# name NATIVE-TRUNK
SW1(config-vlan)# exit

# Delete a VLAN
SW1(config)# no vlan 10

# View VLANs
SW1# show vlan brief                              ! all VLANs + assigned ports
SW1# show vlan id 10                              ! detail for one VLAN
SW1# show vlan name SALES                         ! look up by name

# ── Access Port Configuration ────────────────────────────────────────────────
SW1(config)# interface fastethernet 0/1
SW1(config-if)# switchport mode access            ! this port carries one VLAN, untagged
SW1(config-if)# switchport access vlan 10         ! assign to VLAN 10
SW1(config-if)# switchport nonegotiate            ! disable DTP
SW1(config-if)# exit

# Voice port (data VLAN for PC + voice VLAN for IP phone)
SW1(config)# interface fastethernet 0/5
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10         ! data VLAN — PC traffic
SW1(config-if)# switchport voice vlan 40          ! voice VLAN — phone traffic (tagged)
SW1(config-if)# exit

# ── Trunk Port Configuration ─────────────────────────────────────────────────
SW1(config)# interface gigabitethernet 0/1
SW1(config-if)# switchport trunk encapsulation dot1q   ! 802.1Q standard
SW1(config-if)# switchport mode trunk                  ! carry multiple VLANs tagged
SW1(config-if)# switchport trunk allowed vlan 10,20,30,99  ! whitelist
SW1(config-if)# switchport trunk native vlan 100       ! untagged VLAN on this trunk
SW1(config-if)# switchport nonegotiate                 ! disable DTP
SW1(config-if)# exit

# Verify trunk
SW1# show interfaces gigabitethernet 0/1 trunk
! Check: Mode = on, Encapsulation = 802.1q, Status = trunking
! VLANs allowed and active = 10,20,30,99

SW1# show interfaces trunk                        ! all trunk links at once

# View per-port L2 config
SW1# show interfaces fastethernet 0/1 switchport
! Shows: mode (access/trunk), access VLAN, voice VLAN, trunking VLANs

# ── DTP ──────────────────────────────────────────────────────────────────────
SW1# show dtp interface gigabitethernet 0/1       ! DTP negotiation state
SW1(config-if)# switchport mode dynamic desirable ! actively try to form trunk
SW1(config-if)# switchport mode dynamic auto      ! form trunk only if other side initiates
SW1(config-if)# switchport nonegotiate            ! disable DTP entirely (best practice)

# ── VTP ──────────────────────────────────────────────────────────────────────
SW1(config)# vtp mode transparent                 ! local VLANs only (safest)
SW1(config)# vtp mode server                      ! can create + propagate VLANs
SW1(config)# vtp mode client                      ! receives VLANs, cannot create
SW1(config)# vtp domain CCNA-LAB
SW1(config)# vtp password Cisco123!
SW1# show vtp status                              ! mode, revision, domain, version

# ── STP ──────────────────────────────────────────────────────────────────────
SW1# show spanning-tree                           ! all VLANs
SW1# show spanning-tree vlan 10                   ! one VLAN — root, port roles, states
SW1# show spanning-tree vlan 10 detail            ! verbose with timers and BPDUs
SW1# show spanning-tree summary                   ! mode (rapid-pvst), totals

# Root bridge control
SW1(config)# spanning-tree vlan 10 root primary           ! set priority to beat current root
SW1(config)# spanning-tree vlan 10 root secondary         ! fallback root
SW1(config)# spanning-tree vlan 10 priority 4096          ! manual priority (must be multiple of 4096)

# PortFast — skip 30-sec delay on access ports (never on trunks)
SW1(config-if)# spanning-tree portfast
SW1(config)# spanning-tree portfast default               ! apply globally to all access ports

# BPDU Guard — shut port if it receives a BPDU (rogue switch protection)
SW1(config-if)# spanning-tree bpduguard enable
SW1(config)# spanning-tree portfast bpduguard default

# Root Guard — prevent downstream port from becoming root
SW1(config-if)# spanning-tree guard root

# Loop Guard — protect against unidirectional link failure
SW1(config)# spanning-tree loopguard default

# Recover an err-disabled port
SW1(config-if)# shutdown
SW1(config-if)# no shutdown
SW1(config)# errdisable recovery cause bpduguard          ! auto-recover
SW1(config)# errdisable recovery interval 300
SW1# show errdisable recovery
SW1# show spanning-tree inconsistentports

# ── EtherChannel ─────────────────────────────────────────────────────────────
# LACP (IEEE 802.3ad) — recommended
SW1(config)# interface range gigabitethernet 0/1 - 2
SW1(config-if-range)# channel-protocol lacp
SW1(config-if-range)# channel-group 1 mode active         ! active = initiates LACP
SW1(config-if-range)# exit

SW1(config)# interface port-channel 1
SW1(config-if)# switchport trunk encapsulation dot1q
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport trunk allowed vlan 10,20,30,99
SW1(config-if)# switchport trunk native vlan 100
SW1(config-if)# exit

SW1(config)# port-channel load-balance src-dst-mac        ! hash algorithm

# PAgP (Cisco proprietary) — alternative
SW1(config-if-range)# channel-group 1 mode desirable      ! PAgP desirable
SW1(config-if-range)# channel-group 1 mode auto           ! PAgP passive

# Static (no negotiation)
SW1(config-if-range)# channel-group 1 mode on

# Verify
SW1# show etherchannel summary                            ! P = bundled (good), I = standalone (bad)
SW1# show etherchannel port-channel
SW1# show etherchannel load-balance
SW1# show interfaces port-channel 1

# ── Port Security ─────────────────────────────────────────────────────────────
SW1(config)# interface fastethernet 0/1
SW1(config-if)# switchport mode access
SW1(config-if)# switchport port-security
SW1(config-if)# switchport port-security maximum 2        ! max MACs allowed
SW1(config-if)# switchport port-security mac-address sticky   ! learn dynamically
SW1(config-if)# switchport port-security violation restrict   ! drop+log, don't shutdown
SW1(config-if)# exit

# Manual MAC
SW1(config-if)# switchport port-security mac-address aabb.ccdd.eeff

# Violation modes:
#   protect  = drop silently (no log, no counter)
#   restrict = drop + syslog + counter (port stays up)
#   shutdown = port goes err-disabled (most secure)

SW1# show port-security                                   ! summary all ports
SW1# show port-security interface fastethernet 0/1        ! detail one port
SW1# show port-security address                           ! secured MACs

# ── CDP / LLDP ────────────────────────────────────────────────────────────────
SW1# show cdp neighbors                                   ! Cisco neighbours
SW1# show cdp neighbors detail                            ! with IP addresses
SW1(config)# no cdp run                                   ! disable CDP globally
SW1(config-if)# no cdp enable                             ! disable on one port

SW1(config)# lldp run                                     ! enable LLDP
SW1# show lldp neighbors
SW1# show lldp neighbors detail
SW1(config-if)# no lldp transmit
SW1(config-if)# no lldp receive
```

---

## L2 Hands-On Lab

**Goal:** Build the full L2 switching infrastructure — VLANs, trunks, STP, EtherChannel, port security.

### Exercise 1 — VLAN Creation and Access Ports

```
# On SW1, SW2, SW3 — create the VLAN database first (before assigning ports)
SW1(config)# vlan 10
SW1(config-vlan)# name SALES
SW1(config-vlan)# exit
SW1(config)# vlan 20
SW1(config-vlan)# name HR
SW1(config-vlan)# exit
SW1(config)# vlan 30
SW1(config-vlan)# name IT
SW1(config-vlan)# exit
SW1(config)# vlan 99
SW1(config-vlan)# name MANAGEMENT
SW1(config-vlan)# exit
SW1(config)# vlan 100
SW1(config-vlan)# name NATIVE
SW1(config-vlan)# exit

# On SW2 — assign PCs to VLANs
SW2(config)# interface fastethernet 0/1
SW2(config-if)# switchport mode access
SW2(config-if)# switchport access vlan 10
SW2(config-if)# switchport nonegotiate
SW2(config-if)# exit
SW2(config)# interface fastethernet 0/2
SW2(config-if)# switchport mode access
SW2(config-if)# switchport access vlan 10
SW2(config-if)# switchport nonegotiate
SW2(config-if)# exit

# On SW3
SW3(config)# interface fastethernet 0/1
SW3(config-if)# switchport mode access
SW3(config-if)# switchport access vlan 20
SW3(config-if)# switchport nonegotiate
SW3(config-if)# exit
SW3(config)# interface fastethernet 0/2
SW3(config-if)# switchport mode access
SW3(config-if)# switchport access vlan 30
SW3(config-if)# switchport nonegotiate
SW3(config-if)# exit

# Verify
SW2# show vlan brief
! Fa0/1 and Fa0/2 should appear in VLAN 10 row

SW3# show vlan brief
! Fa0/1 in VLAN 20, Fa0/2 in VLAN 30

# Test — same-VLAN ping (L2 switching only, no router involved)
PC-A> ping 10.10.10.3
! Must succeed — SW2 looks up BB:BB in CAM and forwards directly
```

### Exercise 2 — Watch the CAM Table Build

```
# Before any traffic — CAM table is empty
SW2# show mac address-table
! No dynamic entries yet

# Generate traffic from PC-A
PC-A> ping 10.10.10.3 -c 3

# Now watch the table
SW2# show mac address-table dynamic
! PC-A's MAC now appears on Fa0/1 in VLAN 10
! PC-B's MAC now appears on Fa0/2 in VLAN 10

# Clear the table and watch it rebuild
SW2# clear mac address-table dynamic
SW2# show mac address-table dynamic       ! empty
PC-A> ping 10.10.10.3
SW2# show mac address-table dynamic       ! entries re-appear
```

### Exercise 3 — Trunk Links

```
# Configure trunk SW1 ↔ SW2
SW1(config)# interface gigabitethernet 0/1
SW1(config-if)# switchport trunk encapsulation dot1q
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport trunk allowed vlan 10,20,30,99
SW1(config-if)# switchport trunk native vlan 100
SW1(config-if)# switchport nonegotiate
SW1(config-if)# exit

SW2(config)# interface gigabitethernet 0/1
SW2(config-if)# switchport trunk encapsulation dot1q
SW2(config-if)# switchport mode trunk
SW2(config-if)# switchport trunk allowed vlan 10,20,30,99
SW2(config-if)# switchport trunk native vlan 100
SW2(config-if)# switchport nonegotiate
SW2(config-if)# exit

# Trunk SW1 ↔ SW3
SW1(config)# interface gigabitethernet 0/2
SW1(config-if)# switchport trunk encapsulation dot1q
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport trunk allowed vlan 10,20,30,99
SW1(config-if)# switchport trunk native vlan 100
SW1(config-if)# switchport nonegotiate
SW1(config-if)# exit

SW3(config)# interface gigabitethernet 0/1
SW3(config-if)# switchport trunk encapsulation dot1q
SW3(config-if)# switchport mode trunk
SW3(config-if)# switchport trunk allowed vlan 10,20,30,99
SW3(config-if)# switchport trunk native vlan 100
SW3(config-if)# switchport nonegotiate
SW3(config-if)# exit

# Verify
SW1# show interfaces trunk
! Both Gi0/1 and Gi0/2 should show trunking, VLANs 10,20,30,99 active
```

### Exercise 4 — STP Root Bridge and PortFast

```
# Make SW1 the root bridge for all VLANs
SW1(config)# spanning-tree vlan 10 root primary
SW1(config)# spanning-tree vlan 20 root primary
SW1(config)# spanning-tree vlan 30 root primary

# Verify SW1 is root
SW1# show spanning-tree vlan 10
! Look for: "This bridge is the root"
! All SW1 ports: role = Desg, state = FWD

# Check SW2 and SW3 — their uplinks should be Root Ports
SW2# show spanning-tree vlan 10
! Gi0/1 role = Root, state = FWD

# Enable PortFast + BPDU Guard on all access ports
SW2(config)# interface range fastethernet 0/1 - 2
SW2(config-if-range)# spanning-tree portfast
SW2(config-if-range)# spanning-tree bpduguard enable
SW2(config-if-range)# exit

SW3(config)# interface range fastethernet 0/1 - 2
SW3(config-if-range)# spanning-tree portfast
SW3(config-if-range)# spanning-tree bpduguard enable
SW3(config-if-range)# exit

# Trigger a BPDU Guard violation — connect a switch to Fa0/1 on SW2
# (In Packet Tracer: add a 2960 and cable it to SW2 Fa0/1)
SW2# show interfaces fastethernet 0/1 status
! Status: err-disabled

# Recover
SW2(config)# interface fastethernet 0/1
SW2(config-if)# shutdown
SW2(config-if)# no shutdown
SW2(config-if)# exit
```

### Exercise 5 — Port Security

```
# Configure sticky port security on SW2 Fa0/1
SW2(config)# interface fastethernet 0/1
SW2(config-if)# switchport port-security
SW2(config-if)# switchport port-security maximum 1
SW2(config-if)# switchport port-security mac-address sticky
SW2(config-if)# switchport port-security violation restrict
SW2(config-if)# exit

# Generate traffic from PC-A so its MAC is learned and locked
PC-A> ping 10.10.10.3

# Check the locked MAC
SW2# show port-security interface fastethernet 0/1
! Secure Addresses: 1
! Security Violation Count: 0

# Simulate a violation — in GNS3, change PC-A's MAC address
# Or add a second PC to the same port
# Then ping again:
PC-A> ping 10.10.10.3

SW2# show port-security interface fastethernet 0/1
! Security Violation Count: 1 (restrict mode — port still up, traffic dropped)

SW2# show mac address-table vlan 10
! Only the locked MAC is in the table, new MAC is blocked
```

---

---

# OSI LAYER 3 — NETWORK

---

## L3 Theory: What the Network Layer Does in a LAN Switching Context

A pure L2 switch never reads L3. It forwards frames based on MAC addresses alone. But the moment you need:
- Devices in different VLANs to communicate
- The switch itself to be reachable by IP
- Routing between subnets

…you need Layer 3.

**L3 enters LAN switching in four ways:**

1. **SVI (Switch Virtual Interface)** — a logical L3 IP interface on a VLAN. Gives the switch an IP identity so it can be managed remotely. On a L3 switch with `ip routing` enabled, SVIs also route between VLANs without a separate router.

2. **Router-on-a-Stick (ROAS)** — a router's physical interface carries 802.1Q tagged trunk from the switch. Each VLAN gets a subinterface with an IP address (the default gateway for hosts in that VLAN). The router receives a frame tagged VLAN 10, strips the tag, looks up the destination IP in its routing table, then sends it back out tagged VLAN 20.

3. **L3 Switch (MLS)** — a Catalyst 3560/3750/3850 or higher with `ip routing` enabled routes between SVIs in hardware at wire speed. Faster than ROAS, no external router needed.

4. **ip default-gateway** — on a pure L2 switch (no `ip routing`), this tells the switch where to send packets that are not on the management VLAN subnet (so SSH works from a remote network).

**ARP — the L2/L3 bridge:**
When a host wants to send a packet to an IP address, it must first find the MAC address. ARP (Address Resolution Protocol) broadcasts a L2 frame to FF:FF:FF:FF:FF:FF asking "who has IP 10.10.10.1?". The owner replies with its MAC. The router and switches learn from ARP just like from any other frame.

**IP packet structure (what lives inside the L2 frame payload):**
```
[ Version ][ IHL ][ DSCP/ECN ][ Total Length ][ ID ][ Flags ][ TTL ][ Protocol ][ Checksum ][ Src IP ][ Dst IP ][ Options ][ Data ]
```
The switch on a trunk sees this inside the frame payload — it never reads it unless it is a L3 switch routing.

---

## L3 CLI Commands

```
# ── SVI — Management IP on a L2 switch ───────────────────────────────────────
SW1(config)# interface vlan 99
SW1(config-if)# description MANAGEMENT-SVI
SW1(config-if)# ip address 192.168.99.10 255.255.255.0
SW1(config-if)# no shutdown
SW1(config-if)# exit
SW1(config)# ip default-gateway 192.168.99.1    ! where to send non-local packets

# ── L3 Switch — SVIs for inter-VLAN routing ──────────────────────────────────
SW1(config)# ip routing                         ! enable L3 routing engine

SW1(config)# interface vlan 10
SW1(config-if)# ip address 10.10.10.1 255.255.255.0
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

# ── Router-on-a-Stick (ROAS) on R1 ──────────────────────────────────────────
R1(config)# interface gigabitethernet 0/0
R1(config-if)# no shutdown
R1(config-if)# exit

R1(config)# interface gigabitethernet 0/0.10
R1(config-subif)# encapsulation dot1q 10        ! strip/add 802.1Q VLAN 10 tag
R1(config-subif)# ip address 10.10.10.1 255.255.255.0
R1(config-subif)# exit

R1(config)# interface gigabitethernet 0/0.20
R1(config-subif)# encapsulation dot1q 20
R1(config-subif)# ip address 10.20.20.1 255.255.255.0
R1(config-subif)# exit

R1(config)# interface gigabitethernet 0/0.30
R1(config-subif)# encapsulation dot1q 30
R1(config-subif)# ip address 10.30.30.1 255.255.255.0
R1(config-subif)# exit

# ── Static Routes ─────────────────────────────────────────────────────────────
R1(config)# ip route 192.168.99.0 255.255.255.0 10.10.10.254   ! reach MGMT VLAN
R1(config)# ip route 0.0.0.0 0.0.0.0 203.0.113.1               ! default route to ISP

# ── View L3 State ─────────────────────────────────────────────────────────────
R1# show ip interface brief                     ! all interfaces — IP + up/down status
R1# show ip route                               ! routing table (C=connected, S=static)
R1# show ip route 10.20.20.0                    ! lookup one network
R1# show arp                                    ! ARP table: IP → MAC mappings
SW1# show ip arp                                ! ARP on the switch
R1# show ip interface gigabitethernet 0/0.10    ! detailed L3 info on a subinterface

# ── Ping and Traceroute ────────────────────────────────────────────────────────
R1# ping 10.20.20.2                             ! ICMP echo — L3 reachability
R1# ping 10.20.20.2 source gigabitethernet 0/0.10   ! ping from a specific source IP
R1# traceroute 10.30.30.2                       ! hop-by-hop path
SW1# ping 192.168.99.1                          ! switch testing its own gateway
```

---

## L3 Hands-On Lab

**Goal:** Configure ROAS on R1 and verify that PC-A (VLAN 10) can reach PC-C (VLAN 20) and PC-D (VLAN 30).

### Exercise 1 — Configure ROAS on R1

```
# Step 1: Trunk from SW1 to R1 (on SW1 Gi0/3)
SW1(config)# interface gigabitethernet 0/3
SW1(config-if)# switchport trunk encapsulation dot1q
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport trunk allowed vlan 10,20,30
SW1(config-if)# switchport trunk native vlan 100
SW1(config-if)# switchport nonegotiate
SW1(config-if)# no shutdown
SW1(config-if)# exit

# Step 2: Configure subinterfaces on R1
R1(config)# interface gigabitethernet 0/0
R1(config-if)# no shutdown
R1(config-if)# exit

R1(config)# interface gigabitethernet 0/0.10
R1(config-subif)# encapsulation dot1q 10
R1(config-subif)# ip address 10.10.10.1 255.255.255.0
R1(config-subif)# exit

R1(config)# interface gigabitethernet 0/0.20
R1(config-subif)# encapsulation dot1q 20
R1(config-subif)# ip address 10.20.20.1 255.255.255.0
R1(config-subif)# exit

R1(config)# interface gigabitethernet 0/0.30
R1(config-subif)# encapsulation dot1q 30
R1(config-subif)# ip address 10.30.30.1 255.255.255.0
R1(config-subif)# exit

# Step 3: Verify subinterfaces
R1# show ip interface brief
! Gi0/0.10, Gi0/0.20, Gi0/0.30 should all show up/up with correct IPs
```

### Exercise 2 — Set PC Default Gateways (VPCS)

```
PC-A> ip 10.10.10.2 255.255.255.0 10.10.10.1
PC-B> ip 10.10.10.3 255.255.255.0 10.10.10.1
PC-C> ip 10.20.20.2 255.255.255.0 10.20.20.1
PC-D> ip 10.30.30.2 255.255.255.0 10.30.30.1
```

### Exercise 3 — End-to-End Ping Test

```
# Same-VLAN (L2 switching only — no router involved)
PC-A> ping 10.10.10.3
! Must work. If it fails, check L2 (VLAN, trunk) first.

# Cross-VLAN (L3 routing via R1)
PC-A> ping 10.20.20.2
! Fails? Check:
!   1. SW1 Gi0/3 trunk to R1 — is VLAN 10 and 20 allowed?
!   2. R1 Gi0/0.10 and Gi0/0.20 up/up?
!   3. PC-A default gateway set to 10.10.10.1?

PC-A> ping 10.30.30.2
! Same path: PC-A → SW2 → SW1 → R1 → SW1 → SW3 → PC-D
```

### Exercise 4 — Trace the Routing Path

```
PC-A> trace 10.20.20.2
! Hop 1: 10.10.10.1  ← this is R1 Gi0/0.10 — the L3 boundary
! Hop 2: 10.20.20.2  ← PC-C

# From R1 — view the ARP table (L2→L3 mapping)
R1# show arp
! 10.10.10.2 → AA:AA:AA:AA:AA:AA  (PC-A)
! 10.20.20.2 → CC:CC:CC:CC:CC:CC  (PC-C)
```

### Exercise 5 — Management SVI

```
SW1(config)# interface vlan 99
SW1(config-if)# ip address 192.168.99.10 255.255.255.0
SW1(config-if)# no shutdown
SW1(config-if)# exit
SW1(config)# ip default-gateway 192.168.99.1

SW2(config)# interface vlan 99
SW2(config-if)# ip address 192.168.99.20 255.255.255.0
SW2(config-if)# no shutdown
SW2(config-if)# exit
SW2(config)# ip default-gateway 192.168.99.1

# From SW1 — test reachability to SW2's management IP
SW1# ping 192.168.99.20
! Should succeed if VLAN 99 is on the trunk between SW1 and SW2
```

---

---

# OSI LAYER 4 — TRANSPORT

---

## L4 Theory: What the Transport Layer Does in a LAN Switching Context

A pure Ethernet switch has zero awareness of Layer 4. It does not look at TCP or UDP headers. However, L4 becomes relevant in LAN switching in three important scenarios:

**1. Extended ACLs** — when applied on a L3 switch SVI or router interface, they can match source/destination TCP/UDP port numbers in addition to source/destination IP. This is a L3+L4 filter.

**2. DHCP** — the DHCP client sends on UDP source port 68, destination port 67. The DHCP server replies on UDP source port 67, destination port 68. The `ip helper-address` command on a switch SVI intercepts this UDP broadcast and relays it as a unicast.

**3. SSH management** — when you SSH into the switch, the TCP three-way handshake establishes a L4 connection on port 22 before the L7 SSH session begins.

**Key L4 concepts:**
- **TCP** — connection-oriented, reliable, ordered delivery (uses SYN/ACK/FIN)
- **UDP** — connectionless, no guarantee of delivery (faster, used for DHCP, DNS, NTP, TFTP)
- **Port numbers** — identify which L7 application is talking
  - 22 = SSH, 23 = Telnet, 67/68 = DHCP, 80 = HTTP, 443 = HTTPS, 161 = SNMP, 123 = NTP, 69 = TFTP

**TCP port states relevant to switches:**
When you SSH to a switch, `show tcp brief` shows the TCP connection in ESTAB state. When closed, it moves through FIN-WAIT → TIME-WAIT → CLOSED.

---

## L4 CLI Commands

```
# ── Extended ACL — L4 port matching ─────────────────────────────────────────
# Block Telnet (TCP port 23) from VLAN 10 hosts
R1(config)# ip access-list extended BLOCK_TELNET
R1(config-ext-nacl)# deny tcp 10.10.10.0 0.0.0.255 any eq 23  ! match TCP dst port 23
R1(config-ext-nacl)# permit ip any any                          ! allow everything else
R1(config-ext-nacl)# exit

# Apply to the VLAN 10 subinterface, inbound
R1(config)# interface gigabitethernet 0/0.10
R1(config-if)# ip access-group BLOCK_TELNET in
R1(config-if)# exit

# Block specific ports by name or number
R1(config-ext-nacl)# deny tcp any any eq ssh        ! block SSH (port 22)
R1(config-ext-nacl)# deny udp any any eq 69         ! block TFTP (port 69)
R1(config-ext-nacl)# permit tcp any any eq 80       ! permit HTTP (port 80)
R1(config-ext-nacl)# permit tcp any any eq 443      ! permit HTTPS

# ── Standard ACL — L3 source IP only ─────────────────────────────────────────
R1(config)# access-list 10 permit 10.10.10.0 0.0.0.255
R1(config)# access-list 10 deny any

# Apply
R1(config)# interface gigabitethernet 0/0.20
R1(config-if)# ip access-group 10 in
R1(config-if)# exit

# Verify ACLs
R1# show access-lists                               ! rules + hit counts
R1# show ip interface gigabitethernet 0/0.10        ! which ACL is applied in/out

# ── DHCP — L4 UDP 67/68 ──────────────────────────────────────────────────────
R1(config)# ip dhcp excluded-address 10.10.10.1 10.10.10.10
R1(config)# ip dhcp pool VLAN10
R1(dhcp-config)# network 10.10.10.0 255.255.255.0
R1(dhcp-config)# default-router 10.10.10.1
R1(dhcp-config)# dns-server 8.8.8.8
R1(dhcp-config)# lease 7
R1(dhcp-config)# exit

# DHCP relay on the switch SVI (when DHCP server is in a different VLAN)
SW1(config)# interface vlan 10
SW1(config-if)# ip helper-address 10.30.30.100      ! relay UDP broadcast to server
SW1(config-if)# exit

R1# show ip dhcp binding                            ! IP → MAC (L4 session result)
R1# show ip dhcp pool
R1# show ip dhcp conflict

# ── TCP sessions to the switch ────────────────────────────────────────────────
SW1# show tcp brief                                 ! active TCP connections to this device
SW1# show users                                     ! which VTY lines have active sessions

# Debug L4 on the router
R1# debug ip tcp transactions                       ! TCP SYN/ACK/FIN events
R1# undebug all
```

---

## L4 Hands-On Lab

**Goal:** Use ACLs to enforce L4 traffic policies between VLANs. Test DHCP relay across VLANs.

### Exercise 1 — Block Telnet Between VLANs

```
# Step 1: Create the extended ACL on R1
R1(config)# ip access-list extended VLAN10_POLICY
R1(config-ext-nacl)# remark Block Telnet from SALES to anywhere
R1(config-ext-nacl)# deny tcp 10.10.10.0 0.0.0.255 any eq 23
R1(config-ext-nacl)# remark Allow everything else
R1(config-ext-nacl)# permit ip any any
R1(config-ext-nacl)# exit

R1(config)# interface gigabitethernet 0/0.10
R1(config-if)# ip access-group VLAN10_POLICY in
R1(config-if)# exit

# Step 2: Test — from PC-A, Telnet to PC-D (which is on VLAN 30)
PC-A> telnet 10.30.30.2
! Should be blocked (connection refused or timeout)

# Step 3: SSH should still work
PC-A> ssh -l admin 10.30.30.2
! Should succeed (port 22, not blocked)

# Step 4: Check hit counts
R1# show access-lists VLAN10_POLICY
! The "deny tcp ... eq 23" line should show match count > 0
```

### Exercise 2 — DHCP Relay Across VLANs

```
# Step 1: Configure DHCP server on R1 for VLAN 20
R1(config)# ip dhcp excluded-address 10.20.20.1 10.20.20.10
R1(config)# ip dhcp pool VLAN20_POOL
R1(dhcp-config)# network 10.20.20.0 255.255.255.0
R1(dhcp-config)# default-router 10.20.20.1
R1(dhcp-config)# dns-server 8.8.8.8
R1(dhcp-config)# lease 1
R1(dhcp-config)# exit

# Step 2: Configure PC-C to request DHCP instead of static IP
# (In GNS3 VPCS: dhcp command)
PC-C> dhcp
! Should receive 10.20.20.11 or similar

# Step 3: If DHCP server is in a different subnet, configure helper-address
SW1(config)# interface vlan 20
SW1(config-if)# ip helper-address 10.30.30.100   ! relay to DHCP server
SW1(config-if)# exit

# Step 4: Verify
R1# show ip dhcp binding
! Should show PC-C's MAC mapped to an IP from the VLAN20 pool
! This proves L4 UDP broadcast was relayed as a L3 unicast
```

---

---

# OSI LAYER 5 — SESSION

---

## L5 Theory: What the Session Layer Does in a LAN Switching Context

The Session layer manages the lifecycle of a communication session — establishing it, maintaining it, synchronising it, and tearing it down.

In Cisco IOS, the Session layer manifests as the **management session infrastructure**:

- **Console session** — a direct physical serial connection (L1 cable) that opens a local management session
- **VTY session** — a virtual terminal session over the network (Telnet or SSH), established after a TCP (L4) connection
- **exec-timeout** — the idle session timer; IOS terminates the session at L5 if no input arrives within the configured time
- **login/login local** — authentication at session establishment
- **privilege levels** — control what commands are available within a session

**Session lifecycle in IOS:**
```
1. L4: TCP SYN → SYN-ACK → ACK  (port 22 for SSH, port 23 for Telnet)
2. L5: Session ESTABLISHED — IOS displays the MOTD banner
3. L5: Authentication — username + password prompt
4. L5: Session ACTIVE — user at the prompt
5. L5: exec-timeout fires → Session TERMINATED (logout)
   OR user types "exit" / "logout" → Session TERMINATED
```

**Key L5 concepts:**
- `line console 0` — the physical console port (always present)
- `line vty 0 15` — virtual terminal lines (0–15 means up to 16 simultaneous remote sessions)
- `exec-timeout M S` — idle logout timer (M=minutes, S=seconds). `exec-timeout 0 0` = never timeout.
- `logging synchronous` — prevents syslog messages from fragmenting your command input
- `session-timeout` vs `exec-timeout` — exec-timeout triggers after CLI inactivity; session-timeout is for absolute session duration
- `show users` — which lines have active sessions and from which IP
- `clear line vty X` — forcibly disconnect a user from VTY line X

---

## L5 CLI Commands

```
# ── Console line ──────────────────────────────────────────────────────────────
SW1(config)# line console 0
SW1(config-line)# password Console@123
SW1(config-line)# login                             ! require password
SW1(config-line)# exec-timeout 10 0                ! logout after 10 min idle
SW1(config-line)# logging synchronous              ! keep typing clean
SW1(config-line)# privilege level 15               ! grant full access on console
SW1(config-line)# exit

# ── VTY lines ─────────────────────────────────────────────────────────────────
SW1(config)# line vty 0 15                         ! all 16 virtual terminal lines
SW1(config-line)# transport input ssh              ! SSH only (no Telnet)
SW1(config-line)# login local                      ! use local username database
SW1(config-line)# exec-timeout 5 0                 ! 5-minute idle logout
SW1(config-line)# session-limit 3                  ! max 3 simultaneous SSH sessions
SW1(config-line)# exit

# ── Session visibility ─────────────────────────────────────────────────────────
SW1# show users                                    ! active sessions — line, host IP, idle time
SW1# show line vty 0                               ! detail for one VTY line
SW1# show line                                     ! all lines (console + VTY) status

# ── Disconnect a session ───────────────────────────────────────────────────────
SW1# show users                                    ! note the line number
SW1# clear line vty 2                              ! disconnect VTY line 2

# ── Resume / suspend a session ────────────────────────────────────────────────
# If you SSH from SW1 to SW2:
SW1# ssh -l admin 192.168.99.20
# Press Ctrl+Shift+6 then x to suspend and return to SW1 prompt
SW1# show sessions                                 ! suspended sessions
SW1# 1                                             ! resume session 1

# ── Privilege levels ──────────────────────────────────────────────────────────
# Default: 0 = minimal, 1 = user EXEC, 15 = full privileged EXEC
SW1(config)# username admin privilege 15 secret Admin@123
SW1(config)# username monitor privilege 5 secret Monitor@123

# Assign specific commands to a privilege level
SW1(config)# privilege exec level 5 show interfaces
SW1(config)# privilege exec level 5 show ip route
SW1(config)# privilege exec level 5 ping

# ── Banners ────────────────────────────────────────────────────────────────────
SW1(config)# banner motd # AUTHORISED ACCESS ONLY. All activity is logged. #
SW1(config)# banner login # Enter credentials to proceed. #
SW1(config)# banner exec # Welcome to SW1. Type ? for help. #
```

---

## L5 Hands-On Lab

**Goal:** Configure and test session management — multiple simultaneous SSH sessions, idle timeout, force disconnect.

### Exercise 1 — Configure Session Security

```
# On SW1 — configure all session parameters
SW1(config)# line console 0
SW1(config-line)# exec-timeout 30 0           ! 30-minute console timeout
SW1(config-line)# logging synchronous
SW1(config-line)# exit

SW1(config)# line vty 0 15
SW1(config-line)# transport input ssh
SW1(config-line)# login local
SW1(config-line)# exec-timeout 5 0            ! 5-minute idle logout
SW1(config-line)# exit

# Create two users with different privilege levels
SW1(config)# username admin privilege 15 secret Admin@123
SW1(config)# username viewer privilege 1 secret View@123
```

### Exercise 2 — Open Multiple Sessions

```
# From your PC/GNS3 host — open two SSH sessions to SW1 simultaneously
# Session 1:
ssh -l admin 192.168.99.10

# Session 2 (new terminal):
ssh -l viewer 192.168.99.10

# On SW1 — view both sessions
SW1# show users
! You should see two entries under VTY lines
! Columns: Line, User, Host (IP), Idle, Location
```

### Exercise 3 — Force Disconnect

```
# From the admin session on SW1:
SW1# show users
! Note the VTY line number of the viewer session (e.g. vty 1)

SW1# clear line vty 1
! The viewer session is immediately disconnected
```

### Exercise 4 — Test exec-timeout

```
# Leave the SSH session idle for 5 minutes
# IOS will print:
# "Connection to 192.168.99.10 closed."

# To test without waiting 5 minutes, set a short timeout:
SW1(config)# line vty 0 15
SW1(config-line)# exec-timeout 0 30     ! 30 seconds of idle → logout
SW1(config-line)# exit

# Now open a session and do nothing for 30 seconds
# It will disconnect automatically — L5 session teardown
```

### Exercise 5 — Suspend and Resume a Session

```
# From SW1, SSH into SW2
SW1# ssh -l admin 192.168.99.20
SW2#

# Suspend (do NOT type exit — that closes it)
# Press: Ctrl+Shift+6, then immediately press x
# You are back at SW1# prompt but the SW2 session is still open

SW1# show sessions
!   Conn  Host           Address         Byte  Idle Conn Name
!*   1    192.168.99.20  192.168.99.20   0     0  192.168.99.20

SW1# 1          ! resume session 1
SW2#            ! you are back on SW2
```

---

---

# OSI LAYER 6 — PRESENTATION

---

## L6 Theory: What the Presentation Layer Does in a LAN Switching Context

The Presentation layer handles **data encoding, formatting, and encryption/decryption** so that the application layer can work with data in a standard form regardless of how the lower layers delivered it.

In Cisco IOS, L6 shows up in two concrete places:

**1. Password encryption (`service password-encryption`)**
Without this, passwords stored in `show running-config` are plaintext (Type 0). With it, IOS applies a reversible Vigenère cipher (Type 7) to passwords configured with `password` commands. This is weak — there are online decoders. The `enable secret` command uses MD5 (Type 5) or SHA-256 (Type 8/9), which are one-way hashes, not encryption.

| Type | Algorithm | Reversible | Used by |
|---|---|---|---|
| 0 | Plaintext | Yes | `password` without `service password-encryption` |
| 5 | MD5 hash | No | `enable secret` |
| 7 | Vigenère cipher | Yes | `password` with `service password-encryption` |
| 8 | PBKDF2-SHA256 | No | `username secret` (IOS 15.3+) |
| 9 | Scrypt | No | `username secret` (IOS 15.3+) |

**2. RSA key generation for SSH (`crypto key generate rsa`)**
SSH uses asymmetric encryption. The RSA key pair (public + private) is generated and stored on the device. The public key is exchanged during the SSH handshake. The session encryption uses the negotiated symmetric algorithm (AES by default). The `modulus 2048` specifies the key size — larger is more secure but slightly slower to generate.

**L6 in context:**
- The switch's configuration data format (`show running-config`) is a text representation of a structured data model — that is L6 presentation.
- TFTP file transfer of configs is raw ASCII (L6 encoding).
- When you copy a config file from TFTP, IOS re-parses the text format and applies each line as a command — text format → internal data structure conversion, which is L6 work.

---

## L6 CLI Commands

```
# ── Password Encryption ────────────────────────────────────────────────────────
SW1(config)# service password-encryption        ! apply Type 7 to all passwords

# Check the difference before and after:
SW1# show running-config | include password
! Before: password Console@123        (Type 0 — plaintext)
! After:  password 7 0822455D0A16     (Type 7 — encoded)

# Strong hashing for the enable password
SW1(config)# enable secret Cisco@123            ! Type 5 MD5 — one-way, cannot be reversed
# Modern IOS: use Type 8 or 9
SW1(config)# enable algorithm-type sha256 secret Cisco@123   ! Type 8

# Strong user passwords
SW1(config)# username admin algorithm-type sha256 secret Admin@123  ! Type 8

# ── RSA Key Management (SSH encryption) ───────────────────────────────────────
SW1(config)# ip domain-name lab.local           ! required for key generation
SW1(config)# crypto key generate rsa modulus 2048    ! generate 2048-bit RSA keypair

# View the key
SW1# show crypto key mypubkey rsa               ! view the public key
SW1# show crypto pki certificates               ! if using PKI/certificates

# Delete and regenerate keys (if compromised)
SW1(config)# crypto key zeroize rsa             ! deletes ALL RSA keys
SW1(config)# crypto key generate rsa modulus 2048    ! regenerate

# ── SSH Encryption Settings ───────────────────────────────────────────────────
SW1(config)# ip ssh version 2                   ! SSHv2 uses AES encryption
SW1(config)# ip ssh time-out 60                 ! disconnect if no login within 60 sec
SW1(config)# ip ssh authentication-retries 3   ! max 3 password attempts

SW1# show ip ssh
! Version: 2.0
! Authentication timeout: 60 secs
! Authentication retries: 3

# ── Config encoding — view and backup ─────────────────────────────────────────
SW1# show running-config                        ! text format (L6 presentation of config data)
SW1# show startup-config                        ! saved text format from NVRAM

# Copy config (ASCII text) to TFTP
SW1# copy running-config tftp:
  Address: 192.168.99.100
  Filename: SW1-backup.cfg

# Restore (re-parse text format into running config)
SW1# copy tftp: running-config
  Address: 192.168.99.100
  Filename: SW1-backup.cfg
```

---

## L6 Hands-On Lab

**Goal:** Harden all passwords using proper encryption/hashing, generate SSH keys, and verify no plaintext credentials appear in the config.

### Exercise 1 — Audit Current Password State

```
# Before hardening — check what is exposed
SW1# show running-config | include password
! If you see plaintext passwords here, they are Type 0 — exposed

SW1# show running-config | include secret
! enable secret or username secret should show $1$ (MD5) or $14$ (SHA-256)
```

### Exercise 2 — Apply Service Password-Encryption

```
SW1(config)# service password-encryption

# Now check
SW1# show running-config | include password
! Passwords now show "7 xxxxxxxx" — Type 7 encoded (still weak, but not plaintext)
```

### Exercise 3 — Replace Weak Passwords with Strong Hashes

```
# Replace enable password with enable secret (MD5)
SW1(config)# no enable password                  ! remove old plaintext
SW1(config)# enable secret Cisco@123             ! Type 5 MD5

# Or on modern IOS, use Type 8:
SW1(config)# enable algorithm-type sha256 secret Cisco@123

# Replace line passwords with local user accounts (stronger)
SW1(config)# no username admin
SW1(config)# username admin algorithm-type sha256 privilege 15 secret Admin@123

# Update VTY to use local login
SW1(config)# line vty 0 15
SW1(config-line)# login local
SW1(config-line)# transport input ssh
SW1(config-line)# exit

# Final audit
SW1# show running-config | include password
! Should now show only Type 7 or empty (all switched to secret)
SW1# show running-config | include secret
! Should show $1$ or $14$ hashes — cannot be reversed
```

### Exercise 4 — Generate SSH Keys and Test Encryption

```
# Step 1: Generate keys
SW1(config)# ip domain-name lab.local
SW1(config)# crypto key generate rsa modulus 2048
! "The name for the keys will be: SW1.lab.local"
! "% Generating 2048 bit RSA keys, keys will be non-exportable..."
! "..."  (takes a few seconds)
! "[OK] (elapsed time was X seconds)"

# Step 2: Verify
SW1# show crypto key mypubkey rsa
! Shows the public key in Base64 — this is the L6 encryption material

# Step 3: Confirm SSH is using version 2
SW1(config)# ip ssh version 2
SW1# show ip ssh
! Should show: SSH Enabled - version 2.0

# Step 4: Test encrypted connection
# From another device or your host:
ssh -l admin 192.168.99.10 -v
! In verbose mode (-v), you can see the encryption negotiation:
! "kex: server->client: aes128-ctr ..."  ← L6 symmetric cipher negotiated
```

### Exercise 5 — Backup Config and Restore (L6 encoding)

```
# Backup (config data encoded as ASCII text)
SW1# copy running-config tftp:
  Address or name of remote host? 192.168.99.100
  Destination filename [SW1-confg]? SW1-backup-$(date).cfg

# View the backup file
SW1# more flash:SW1-backup.cfg

# Wipe and restore to test
SW1# erase startup-config
SW1# reload
! After reboot — restore from TFTP:
SW1# copy tftp: running-config
  Address: 192.168.99.100
  Filename: SW1-backup.cfg
```

---

---

# OSI LAYER 7 — APPLICATION

---

## L7 Theory: What the Application Layer Does in a LAN Switching Context

Layer 7 is the layer that actual network applications use to communicate. The switch itself is the host for several L7 protocols — it uses them to be managed, to get time, to discover the network, and to distribute IP addresses.

**L7 protocols that run on or through a Cisco switch:**

| Protocol | Transport | Port | Purpose |
|---|---|---|---|
| SSH | TCP | 22 | Encrypted remote CLI management |
| Telnet | TCP | 23 | Unencrypted remote CLI (avoid in production) |
| SNMP | UDP | 161/162 | Network monitoring — read/write device stats |
| TFTP | UDP | 69 | Transfer config files, IOS images |
| NTP | UDP | 123 | Time synchronisation |
| DNS | UDP/TCP | 53 | Hostname resolution (used by IOS for `ping hostname`) |
| DHCP | UDP | 67/68 | IP address assignment to hosts |
| HTTP/HTTPS | TCP | 80/443 | Web-based device management (optional) |
| Syslog | UDP | 514 | Send log messages to a central log server |
| CDP | L2 (no IP) | — | Cisco device discovery |
| LLDP | L2 (no IP) | — | IEEE device discovery |

**How L7 interacts with the switch:**
- When you type `ssh -l admin 192.168.99.10`, your SSH client (L7) negotiates protocol version, authentication, and encryption. The switch's SSH daemon (L7) responds. This all requires a working path: L1 cable → L2 frame → L3 IP route → L4 TCP port 22 → L5 session → L6 encryption → L7 SSH protocol.
- DHCP discover from a PC is a L7 message inside a UDP datagram (L4) inside a broadcast IP packet (L3) inside a broadcast Ethernet frame (L2). The switch relays it at L3 via `ip helper-address`.
- NTP queries travel as UDP packets to port 123. After synchronisation, the switch's clock is accurate, which makes log timestamps meaningful.

---

## L7 CLI Commands

```
# ── SSH (L7 Application) ──────────────────────────────────────────────────────
SW1(config)# ip ssh version 2
SW1(config)# ip ssh time-out 60
SW1(config)# ip ssh authentication-retries 3
SW1# show ip ssh                                ! SSH enabled, version, timeout
SW1# show ssh                                   ! active SSH sessions with encryption details

# SSH from one switch to another
SW1# ssh -l admin 192.168.99.20                ! open SSH session to SW2
SW1# ssh -v 2 -l admin 192.168.99.20           ! force SSHv2

# ── Telnet (disable it) ───────────────────────────────────────────────────────
# Telnet sends passwords in plaintext — disable it
SW1(config)# line vty 0 15
SW1(config-line)# transport input ssh          ! SSH only, no Telnet
SW1(config-line)# exit

# ── NTP ───────────────────────────────────────────────────────────────────────
SW1(config)# ntp server 216.239.35.0           ! Google NTP
SW1(config)# ntp server 216.239.35.4 prefer    ! preferred server
SW1(config)# ntp update-calendar               ! update hardware clock too
SW1(config)# clock timezone EST -5
SW1(config)# clock summer-time EDT recurring

SW1# show ntp status                           ! sync state, stratum level, reference
SW1# show ntp associations                     ! NTP peers, offset, jitter
SW1# show clock                                ! current time (should show authoritative *)

# Configure R1 as NTP server for the switches (in lab without internet)
R1(config)# ntp master 1                       ! R1 is stratum 1 (lab only)
SW1(config)# ntp server 10.10.10.1             ! switches sync from R1

# ── SNMP ──────────────────────────────────────────────────────────────────────
SW1(config)# snmp-server community public RO   ! read-only community string
SW1(config)# snmp-server community private RW  ! read-write (dangerous — change name!)
SW1(config)# snmp-server location "Server Room A"
SW1(config)# snmp-server contact "admin@lab.local"
SW1(config)# snmp-server host 192.168.99.100 version 2c public  ! send traps here
SW1(config)# snmp-server enable traps          ! enable SNMP trap generation

SW1# show snmp                                 ! SNMP stats
SW1# show snmp community                       ! configured community strings

# ── Syslog ────────────────────────────────────────────────────────────────────
SW1(config)# logging host 192.168.99.100       ! send logs to syslog server
SW1(config)# logging trap informational        ! minimum severity (0=emerg, 7=debug)
SW1(config)# logging source-interface vlan 99  ! which IP to send logs from
SW1(config)# service timestamps log datetime msec  ! add timestamps to log messages

SW1# show logging                              ! log buffer and configuration

# ── DNS ───────────────────────────────────────────────────────────────────────
SW1(config)# ip domain-name lab.local          ! append this to unqualified hostnames
SW1(config)# ip name-server 8.8.8.8            ! DNS server for hostname resolution
SW1(config)# ip name-server 8.8.4.4            ! secondary DNS
SW1(config)# no ip domain-lookup               ! disable if you don't want DNS (stops typo lookups)

SW1# show hosts                                ! cached DNS entries

# ── HTTP/HTTPS Management ─────────────────────────────────────────────────────
SW1(config)# ip http server                    ! enable web GUI (HTTP — plaintext)
SW1(config)# ip http secure-server             ! enable HTTPS web GUI
SW1(config)# ip http authentication local      ! use local users for web login
SW1(config)# no ip http server                 ! disable HTTP (best practice — use HTTPS)

# ── TFTP ──────────────────────────────────────────────────────────────────────
SW1# copy running-config tftp:                 ! send config to TFTP server
SW1# copy tftp: flash:                         ! download IOS image from TFTP
SW1# copy tftp: running-config                 ! restore config from TFTP

# ── DHCP (L7 runs on the router or L3 switch) ─────────────────────────────────
R1(config)# ip dhcp excluded-address 10.10.10.1 10.10.10.10
R1(config)# ip dhcp pool VLAN10
R1(dhcp-config)# network 10.10.10.0 255.255.255.0
R1(dhcp-config)# default-router 10.10.10.1
R1(dhcp-config)# dns-server 8.8.8.8
R1(dhcp-config)# domain-name lab.local
R1(dhcp-config)# lease 1
R1(dhcp-config)# exit

R1# show ip dhcp binding                       ! IP → MAC → lease expiry
R1# show ip dhcp pool                          ! pool stats
R1# show ip dhcp conflict                      ! duplicate IPs detected
R1# debug ip dhcp server events                ! watch DISCOVER/OFFER/REQUEST/ACK in real time
```

---

## L7 Hands-On Lab

**Goal:** Configure SSH, NTP, SNMP, Syslog, and DHCP. Verify each L7 service is working.

### Exercise 1 — SSH Hardening and Test

```
# On SW1 — full SSH config
SW1(config)# ip domain-name lab.local
SW1(config)# crypto key generate rsa modulus 2048
SW1(config)# ip ssh version 2
SW1(config)# ip ssh time-out 60
SW1(config)# ip ssh authentication-retries 3
SW1(config)# username admin algorithm-type sha256 privilege 15 secret Admin@123
SW1(config)# line vty 0 15
SW1(config-line)# transport input ssh
SW1(config-line)# login local
SW1(config-line)# exit

# Test from SW2 (SSH client to SW1)
SW2# ssh -l admin 192.168.99.10
! Enter password: Admin@123
! SW1# prompt appears — you are remotely managing SW1 over SSH (L7 over L6/L5/L4/L3/L2/L1)

# Verify on SW1
SW1# show ssh
! Should show an active session with client IP and encryption details

SW1# show users
! VTY line with SW2's management IP as the source
```

### Exercise 2 — NTP Time Synchronisation

```
# In GNS3 lab — R1 acts as NTP master (no internet access)
R1(config)# ntp master 1
R1(config)# clock timezone UTC 0

# All switches sync from R1
SW1(config)# ntp server 10.10.10.1
SW2(config)# ntp server 10.10.10.1
SW3(config)# ntp server 10.10.10.1

# Wait 1–2 minutes (NTP polling interval), then verify
SW1# show ntp status
! "Clock is synchronized" — the star (*) symbol confirms sync
! Stratum 2 (R1 is stratum 1, so SW1 is stratum 2)

SW1# show ntp associations
! R1's IP should show * prefix = current sync source

SW1# show clock
! 09:30:15.432 UTC Mon Dec 28 2026
```

### Exercise 3 — SNMP Read Test

```
# Configure SNMP on SW1
SW1(config)# snmp-server community CCNA_READ RO
SW1(config)# snmp-server location "GNS3 Lab"
SW1(config)# snmp-server contact "admin@lab.local"

# From a Linux host or PC with snmpwalk installed (outside GNS3):
# snmpwalk -v2c -c CCNA_READ 192.168.99.10 1.3.6.1.2.1.1
# This walks the system MIB and returns: hostname, location, contact, uptime

# If no SNMP client is available, verify SNMP is configured:
SW1# show snmp                   ! shows incoming/outgoing SNMP packet counts
SW1# show snmp community         ! shows configured community strings
```

### Exercise 4 — Syslog

```
# Configure SW1 to log to a syslog server (R1 can serve as log destination in lab)
SW1(config)# service timestamps log datetime msec
SW1(config)# logging host 192.168.99.100
SW1(config)# logging trap debugging              ! send all messages severity 7 and above
SW1(config)# logging source-interface vlan 99

# Trigger a log event to test
SW1(config)# interface fastethernet 0/1
SW1(config-if)# shutdown
SW1(config-if)# no shutdown
SW1(config-if)# exit

# Check the local log buffer
SW1# show logging
! You should see interface down/up messages with timestamps:
! Dec 28 09:31:00.123: %LINK-3-UPDOWN: Interface FastEthernet0/1, changed state to down
! Dec 28 09:31:01.456: %LINK-3-UPDOWN: Interface FastEthernet0/1, changed state to up
```

### Exercise 5 — DHCP End-to-End Test

```
# R1 as DHCP server for VLAN 10 (already configured from L4 lab)
# PC-A requests an IP via DHCP:
PC-A> dhcp
! PC-A sends: Discover (broadcast, UDP 68→67)
! R1 receives (or relay forwards it): Offer (unicast, UDP 67→68)
! PC-A: Request → R1: ACK → PC-A gets an IP

# Watch the DHCP exchange in real time
R1# debug ip dhcp server events
! You will see:
! DHCPD: DHCPDISCOVER received from client (MAC) on interface Gi0/0.10
! DHCPD: Sending DHCPOFFER to client 10.10.10.11
! DHCPD: DHCPREQUEST from client ...
! DHCPD: Sending DHCPACK to 10.10.10.11

R1# undebug all

# Verify the binding
R1# show ip dhcp binding
! 10.10.10.11 → AA:AA:AA:AA:AA:AA → expires ...

# Test: PC-A should now be able to ping the gateway
PC-A> ping 10.10.10.1
```

---

---

# OSI Full Stack: End-to-End Flow Summary

---

## How All 7 Layers Work Together: One Ping, All Layers

**Scenario:** PC-A (VLAN 10, 10.10.10.2) pings PC-C (VLAN 20, 10.20.20.2).

```
┌─────┬────────────┬──────────────────────────────────────────────────────┐
│Layer│ Name       │ What happens                                         │
├─────┼────────────┼──────────────────────────────────────────────────────┤
│ L7  │Application │ ICMP echo request created (ping application)         │
│ L6  │Presentation│ No transformation needed for ICMP                    │
│ L5  │Session     │ No session needed for ICMP (connectionless)          │
│ L4  │Transport   │ ICMP runs directly over IP — no L4 header            │
│ L3  │Network     │ IP packet: src=10.10.10.2, dst=10.20.20.2, TTL=64   │
│     │            │ ARP: "who has 10.10.10.1 (gateway)?"                │
│ L2  │Data Link   │ Ethernet frame: src=PC-A_MAC, dst=R1_MAC            │
│     │            │ SW2: adds VLAN 10 tag on trunk to SW1               │
│     │            │ SW1: forwards to R1 trunk port                      │
│ L1  │Physical    │ Bits transmitted over copper at 1 Gbps              │
├─────┼────────────┼──────────────────────────────────────────────────────┤
│ R1  │ L2→L3      │ Strips VLAN 10 tag, reads IP dst=10.20.20.2        │
│     │            │ Routing table: 10.20.20.0/24 → Gi0/0.20            │
│     │            │ ARP: "who has 10.20.20.2?"                         │
│     │            │ New L2 frame: src=R1_MAC, dst=PC-C_MAC, tag=VLAN20 │
├─────┼────────────┼──────────────────────────────────────────────────────┤
│ L1  │Physical    │ Bits from R1 to SW1                                 │
│ L2  │Data Link   │ SW1: reads VLAN 20 tag, forwards toward SW3        │
│     │            │ SW3: strips tag, forwards out access port Fa0/1    │
│ L3  │Network     │ IP packet arrives at PC-C: dst=10.20.20.2 = mine ✓ │
│ L7  │Application │ ICMP echo reply sent back to PC-A                  │
└─────┴────────────┴──────────────────────────────────────────────────────┘
```

---

## Master Troubleshooting: OSI Bottom-Up

```
PROBLEM → Start at L1, work up

L1 CHECK:
  SW# show interfaces status          → connected? right speed/duplex?
  SW# show interfaces fa0/1           → 0 CRC? 0 input errors? 0 runts?

L2 CHECK:
  SW# show vlan brief                 → port in correct VLAN?
  SW# show interfaces trunk           → trunk up? VLAN allowed?
  SW# show mac address-table          → both MACs learned?
  SW# show spanning-tree vlan 10      → port Forwarding (not Blocking)?
  SW# show port-security interface    → no violations blocking traffic?

L3 CHECK:
  R1# show ip interface brief         → subinterfaces up/up?
  R1# show ip route                   → routes for both subnets?
  PC> ping <gateway IP>               → can PC reach its own gateway?
  R1# show arp                        → router knows both MACs?

L4 CHECK:
  R1# show access-lists               → ACL blocking traffic?
  R1# show ip interface               → ACL applied in correct direction?

L5 CHECK:
  SW# show users                      → session established?
  SW# show line vty 0                 → transport input = ssh?

L6 CHECK:
  SW# show ip ssh                     → SSH enabled, version 2?
  SW# show crypto key mypubkey rsa    → RSA keys exist?

L7 CHECK:
  SW# show ntp status                 → clock synchronised?
  R1# show ip dhcp binding            → DHCP assigned an IP?
  SW# show logging                    → any error messages in log?
```

---

## OSI → Feature → CLI Master Table

| OSI | Feature | Key CLI |
|---|---|---|
| **L1** | Speed / Duplex | `speed`, `duplex`, `no shutdown` |
| **L1** | Error counters | `show interfaces` (CRC, runts, giants) |
| **L1** | Port on/off | `shutdown` / `no shutdown` |
| **L2** | MAC learning | `show mac address-table`, `clear mac address-table` |
| **L2** | VLAN | `vlan`, `switchport access vlan`, `show vlan brief` |
| **L2** | Trunk | `switchport mode trunk`, `encapsulation dot1q`, `show interfaces trunk` |
| **L2** | 802.1Q tag | `encapsulation dot1q <vlan>` (on router subif) |
| **L2** | DTP | `switchport mode`, `switchport nonegotiate` |
| **L2** | VTP | `vtp mode transparent`, `show vtp status` |
| **L2** | STP | `spanning-tree vlan priority`, `root primary`, `portfast`, `bpduguard` |
| **L2** | EtherChannel | `channel-group`, `port-channel`, `show etherchannel summary` |
| **L2** | Port Security | `switchport port-security`, `show port-security` |
| **L2** | CDP / LLDP | `show cdp neighbors`, `lldp run`, `show lldp neighbors` |
| **L3** | SVI | `interface vlan X`, `ip address` |
| **L3** | ROAS | `encapsulation dot1q`, `ip address` on subinterface |
| **L3** | Gateway | `ip default-gateway`, `ip routing` |
| **L3** | Static route | `ip route <net> <mask> <next-hop>` |
| **L3** | ARP | `show arp`, `clear arp-cache` |
| **L4** | ACL (standard) | `access-list`, source IP match |
| **L4** | ACL (extended) | `ip access-list extended`, `eq <port>` |
| **L4** | DHCP relay | `ip helper-address` |
| **L5** | Console / VTY | `line console 0`, `line vty 0 15`, `exec-timeout` |
| **L5** | Session | `show users`, `clear line vty X`, `show sessions` |
| **L6** | Password hash | `enable secret`, `service password-encryption`, `algorithm-type sha256` |
| **L6** | RSA keys | `crypto key generate rsa modulus 2048`, `show crypto key mypubkey rsa` |
| **L7** | SSH | `ip ssh version 2`, `show ssh` |
| **L7** | NTP | `ntp server`, `ntp master`, `show ntp status` |
| **L7** | SNMP | `snmp-server community`, `show snmp` |
| **L7** | Syslog | `logging host`, `logging trap`, `show logging` |
| **L7** | DHCP | `ip dhcp pool`, `show ip dhcp binding` |
| **L7** | DNS | `ip domain-name`, `ip name-server`, `show hosts` |

---

> **Final reminder:** The OSI model is not academic — it is the most practical troubleshooting tool you have.  
> Every problem in a network has a layer. Find the layer, and you find the fix.  
> L1 up? → L2 correct? → L3 reachable? → L4 not blocked? → L5 session open? → L6 encrypted? → L7 responding?
