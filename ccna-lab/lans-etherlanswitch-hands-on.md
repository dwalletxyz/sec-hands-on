# LANs + EtherSwitch: Fully Working Hands-On Security Lab
## Based on the Local Area Networks Diagram — All 7 OSI Layers

> **Source diagram:** `resource/local area network.png`
> Three independent LANs (Green, Blue, Red) each with their own switches and PCs,
> connected to each other through a WAN cloud via border routers.
> This lab makes that entire topology fully operational — with security at every layer.

---



---
## Topology From the Diagram

```
 GREEN LAN                        WAN CLOUD                      RED LAN
 ─────────────────                ───────────                 ─────────────────────
  PC-G1 ─┐                                                   ┌─ PC-R1   PC-R2
  PC-G2 ─┤─ SW-G ─── R-GREEN ─────── CLOUD ─────── R-RED ───┤─ SW-R1 ─┬─ PC-R3
  PC-G3 ─┘            (gi0/0)      (172.16.0.0/30) (gi0/0)  │         └─ SW-R2 ─ PC-R4
                                                              └─ PC-R5   PC-R6
                                        │
                                   R-BLUE (gi0/1)
                                        │
                               BLUE LAN ─────────────────────────────────
                                SW-B1 ─── SW-B2 ─── PC-B4
                                 │   \               PC-B5
                               PC-B1  PC-B3          PC-B6
                               PC-B2
```

**IP Addressing Plan:**

| Device    | Interface / VLAN        | IP Address        | Subnet          | Purpose              |
|-----------|------------------------|-------------------|-----------------|----------------------|
| R-GREEN   | Gi0/0 (LAN)            | 10.1.0.1          | 10.1.0.0/24     | Green LAN gateway    |
| R-GREEN   | Gi0/1 (WAN)            | 172.16.0.1        | 172.16.0.0/30   | WAN link to cloud    |
| R-RED     | Gi0/0 (LAN)            | 10.3.0.1          | 10.3.0.0/24     | Red LAN gateway      |
| R-RED     | Gi0/1 (WAN)            | 172.16.0.5        | 172.16.0.4/30   | WAN link to cloud    |
| R-BLUE    | Gi0/0 (LAN)            | 10.2.0.1          | 10.2.0.0/24     | Blue LAN gateway     |
| R-BLUE    | Gi0/1 (WAN)            | 172.16.0.9        | 172.16.0.8/30   | WAN link to cloud    |
| SW-G      | VLAN 99 (SVI)          | 10.1.0.10         | 10.1.0.0/24     | Green switch MGMT    |
| SW-B1     | VLAN 99 (SVI)          | 10.2.0.10         | 10.2.0.0/24     | Blue SW1 MGMT        |
| SW-B2     | VLAN 99 (SVI)          | 10.2.0.11         | 10.2.0.0/24     | Blue SW2 MGMT        |
| SW-R1     | VLAN 99 (SVI)          | 10.3.0.10         | 10.3.0.0/24     | Red SW1 MGMT         |
| SW-R2     | VLAN 99 (SVI)          | 10.3.0.11         | 10.3.0.0/24     | Red SW2 MGMT         |
| PC-G1–G3  | NIC                    | 10.1.0.101–103    | 10.1.0.0/24     | Green workstations   |
| PC-B1–B6  | NIC                    | 10.2.0.101–106    | 10.2.0.0/24     | Blue workstations    |
| PC-R1–R6  | NIC                    | 10.3.0.101–106    | 10.3.0.0/24     | Red workstations     |

**VLAN Plan (all three LANs):**

| VLAN | Name       | Subnet          | Usage                              |
|------|------------|-----------------|------------------------------------|
| 10   | USERS      | VLAN per LAN    | End-user workstations              |
| 20   | SERVERS    | VLAN per LAN    | Servers / printers (future-use)    |
| 99   | MANAGEMENT | 10.x.0.0/24     | Switch SSH management              |
| 100  | NATIVE     | —               | 802.1Q native VLAN (no data)       |
| 999  | BLACKHOLE  | —               | Unused ports dumped here           |

---

---

# OSI LAYER 1 — PHYSICAL

---

## What L1 Means in This Topology

Every cable in the diagram is a Physical layer concern. The switches (EtherSwitch icons) connect to PCs over FastEthernet and to routers/uplinks over GigabitEthernet. Getting L1 wrong (duplex mismatch, speed mismatch, dead transceiver) means nothing above it works.

**Physical layer facts from the diagram:**
- PC-to-Switch links: FastEthernet (100 Mbps, full-duplex)
- Switch-to-Switch links: GigabitEthernet (1 Gbps, full-duplex)
- Switch-to-Router links: GigabitEthernet (1 Gbps, full-duplex)
- WAN links (router-to-cloud): Serial or GigabitEthernet — treat as point-to-point

**L1 error types to know:**

| Counter | Cause | Fix |
|---------|-------|-----|
| Runts | Frames < 64 bytes — collision / duplex mismatch | Fix duplex |
| Giants | Frames > 1518 bytes — MTU mismatch | Fix MTU |
| CRC | Corrupt signal — bad cable or NIC | Replace cable |
| Late collision | Full/half duplex mismatch — collision after 64 bytes | Match duplex both ends |
| Input errors | General signal decode failure | Check cable, transceiver |

---

## L1 Configuration — All Switches

```
! ════════════════════════════════════════════════════════
! STEP 1: Green LAN — SW-G physical setup
! ════════════════════════════════════════════════════════

SW-G(config)# interface range fastethernet 0/1 - 3
SW-G(config-if-range)# description PC-to-Switch_GreenLAN
SW-G(config-if-range)# speed 100
SW-G(config-if-range)# duplex full
SW-G(config-if-range)# no shutdown
SW-G(config-if-range)# exit

! Uplink to R-GREEN
SW-G(config)# interface gigabitethernet 0/1
SW-G(config-if)# description UPLINK_to_R-GREEN
SW-G(config-if)# speed 1000
SW-G(config-if)# duplex full
SW-G(config-if)# no shutdown
SW-G(config-if)# exit

! Shut unused ports (security hardening at L1)
SW-G(config)# interface range fastethernet 0/4 - 24
SW-G(config-if-range)# description UNUSED-SHUTDOWN
SW-G(config-if-range)# shutdown
SW-G(config-if-range)# exit


! ════════════════════════════════════════════════════════
! STEP 2: Blue LAN — SW-B1 (core/uplink switch)
! ════════════════════════════════════════════════════════

SW-B1(config)# interface range fastethernet 0/1 - 2
SW-B1(config-if-range)# description PC-B1-B2_BlueLAN
SW-B1(config-if-range)# speed 100
SW-B1(config-if-range)# duplex full
SW-B1(config-if-range)# no shutdown
SW-B1(config-if-range)# exit

SW-B1(config)# interface fastethernet 0/3
SW-B1(config-if)# description PC-B3_BlueLAN
SW-B1(config-if)# speed 100
SW-B1(config-if)# duplex full
SW-B1(config-if)# no shutdown
SW-B1(config-if)# exit

! Uplink to R-BLUE
SW-B1(config)# interface gigabitethernet 0/1
SW-B1(config-if)# description UPLINK_to_R-BLUE
SW-B1(config-if)# speed 1000
SW-B1(config-if)# duplex full
SW-B1(config-if)# no shutdown
SW-B1(config-if)# exit

! Downlink to SW-B2
SW-B1(config)# interface gigabitethernet 0/2
SW-B1(config-if)# description DOWNLINK_to_SW-B2
SW-B1(config-if)# speed 1000
SW-B1(config-if)# duplex full
SW-B1(config-if)# no shutdown
SW-B1(config-if)# exit

! Shut unused
SW-B1(config)# interface range fastethernet 0/4 - 24
SW-B1(config-if-range)# shutdown
SW-B1(config-if-range)# exit


! ════════════════════════════════════════════════════════
! STEP 3: Blue LAN — SW-B2 (access switch)
! ════════════════════════════════════════════════════════

SW-B2(config)# interface range fastethernet 0/1 - 3
SW-B2(config-if-range)# description PC-B4-B5-B6_BlueLAN
SW-B2(config-if-range)# speed 100
SW-B2(config-if-range)# duplex full
SW-B2(config-if-range)# no shutdown
SW-B2(config-if-range)# exit

SW-B2(config)# interface gigabitethernet 0/1
SW-B2(config-if)# description UPLINK_to_SW-B1
SW-B2(config-if)# speed 1000
SW-B2(config-if)# duplex full
SW-B2(config-if)# no shutdown
SW-B2(config-if)# exit

SW-B2(config)# interface range fastethernet 0/4 - 24
SW-B2(config-if-range)# shutdown
SW-B2(config-if-range)# exit


! ════════════════════════════════════════════════════════
! STEP 4: Red LAN — SW-R1 (core) + SW-R2 (access)
! ════════════════════════════════════════════════════════

! SW-R1 connects: PC-R1, PC-R2 directly + uplink to R-RED + downlink to SW-R2
SW-R1(config)# interface range fastethernet 0/1 - 2
SW-R1(config-if-range)# description PC-R1-R2_RedLAN
SW-R1(config-if-range)# speed 100
SW-R1(config-if-range)# duplex full
SW-R1(config-if-range)# no shutdown
SW-R1(config-if-range)# exit

SW-R1(config)# interface gigabitethernet 0/1
SW-R1(config-if)# description UPLINK_to_R-RED
SW-R1(config-if)# speed 1000
SW-R1(config-if)# duplex full
SW-R1(config-if)# no shutdown
SW-R1(config-if)# exit

SW-R1(config)# interface gigabitethernet 0/2
SW-R1(config-if)# description DOWNLINK_to_SW-R2
SW-R1(config-if)# speed 1000
SW-R1(config-if)# duplex full
SW-R1(config-if)# no shutdown
SW-R1(config-if)# exit

SW-R1(config)# interface range fastethernet 0/3 - 24
SW-R1(config-if-range)# shutdown
SW-R1(config-if-range)# exit

! SW-R2 connects: PC-R3, PC-R4, PC-R5, PC-R6
SW-R2(config)# interface range fastethernet 0/1 - 4
SW-R2(config-if-range)# description PC-R3-R6_RedLAN
SW-R2(config-if-range)# speed 100
SW-R2(config-if-range)# duplex full
SW-R2(config-if-range)# no shutdown
SW-R2(config-if-range)# exit

SW-R2(config)# interface gigabitethernet 0/1
SW-R2(config-if)# description UPLINK_to_SW-R1
SW-R2(config-if)# speed 1000
SW-R2(config-if)# duplex full
SW-R2(config-if)# no shutdown
SW-R2(config-if)# exit

SW-R2(config)# interface range fastethernet 0/5 - 24
SW-R2(config-if-range)# shutdown
SW-R2(config-if-range)# exit
```

## L1 Verification

```
! Check all ports — look for connected / notconnect / disabled
SW-G# show interfaces status
SW-B1# show interfaces status
SW-R1# show interfaces status

! Check for L1 errors (should all be 0)
SW-B1# show interfaces gigabitethernet 0/2
! Look for: "0 input errors, 0 CRC, 0 runts, 0 giants, 0 late collision"

! Verify the uplinks are up/up
SW-G# show interfaces gigabitethernet 0/1
! "GigabitEthernet0/1 is up, line protocol is up"

! Confirm unused ports are shut
SW-G# show interfaces status | include disabled
! fa0/4 through fa0/24 all show disabled
```

**Expected result:** All active ports show `connected`, unused ports show `disabled`, zero error counters on uplinks.

---

---

# OSI LAYER 2 — DATA LINK

---

## What L2 Means in This Topology

Each coloured group in the diagram is a separate L2 broadcast domain. VLANs enforce that isolation even on shared switches. The trunk links between switches carry 802.1Q tags so frames stay in the right VLAN. STP prevents the loops that the redundant paths in the Red LAN (SW-R1 → SW-R2) would otherwise create.

**L2 security threats in this topology:**
- MAC flooding — attacker fills CAM table, forcing all traffic to flood
- VLAN hopping — attacker on VLAN 10 accesses VLAN 20 via double-tagging
- Rogue switch — attacker plugs in a switch and wins STP root election
- Rogue DHCP — attacker injects false default gateway via fake DHCP replies

---

## L2 Configuration — VLANs, Trunks, STP, Port Security

```
! ════════════════════════════════════════════════════════
! STEP 1: Create VLAN database on every switch
! (do this before assigning any ports)
! ════════════════════════════════════════════════════════

! Repeat the same block on SW-G, SW-B1, SW-B2, SW-R1, SW-R2
! Shown here for SW-G; apply identically on the others

SW-G(config)# vlan 10
SW-G(config-vlan)# name USERS
SW-G(config-vlan)# exit
SW-G(config)# vlan 20
SW-G(config-vlan)# name SERVERS
SW-G(config-vlan)# exit
SW-G(config)# vlan 99
SW-G(config-vlan)# name MANAGEMENT
SW-G(config-vlan)# exit
SW-G(config)# vlan 100
SW-G(config-vlan)# name NATIVE-TRUNK
SW-G(config-vlan)# exit
SW-G(config)# vlan 999
SW-G(config-vlan)# name BLACKHOLE
SW-G(config-vlan)# exit

SW-G# show vlan brief
! All 5 VLANs should appear. No ports assigned yet.


! ════════════════════════════════════════════════════════
! STEP 2: Access ports — assign PCs to VLAN 10
! ════════════════════════════════════════════════════════

! GREEN — SW-G
SW-G(config)# interface range fastethernet 0/1 - 3
SW-G(config-if-range)# switchport mode access
SW-G(config-if-range)# switchport access vlan 10
SW-G(config-if-range)# switchport nonegotiate       ! disable DTP
SW-G(config-if-range)# exit

! BLUE — SW-B1 (PC-B1, PC-B2, PC-B3)
SW-B1(config)# interface range fastethernet 0/1 - 3
SW-B1(config-if-range)# switchport mode access
SW-B1(config-if-range)# switchport access vlan 10
SW-B1(config-if-range)# switchport nonegotiate
SW-B1(config-if-range)# exit

! BLUE — SW-B2 (PC-B4, PC-B5, PC-B6)
SW-B2(config)# interface range fastethernet 0/1 - 3
SW-B2(config-if-range)# switchport mode access
SW-B2(config-if-range)# switchport access vlan 10
SW-B2(config-if-range)# switchport nonegotiate
SW-B2(config-if-range)# exit

! RED — SW-R1 (PC-R1, PC-R2)
SW-R1(config)# interface range fastethernet 0/1 - 2
SW-R1(config-if-range)# switchport mode access
SW-R1(config-if-range)# switchport access vlan 10
SW-R1(config-if-range)# switchport nonegotiate
SW-R1(config-if-range)# exit

! RED — SW-R2 (PC-R3 through PC-R6)
SW-R2(config)# interface range fastethernet 0/1 - 4
SW-R2(config-if-range)# switchport mode access
SW-R2(config-if-range)# switchport access vlan 10
SW-R2(config-if-range)# switchport nonegotiate
SW-R2(config-if-range)# exit

! Move unused ports to BLACKHOLE VLAN (VLAN hopping defence)
! Already shutdown from L1, but assign them to 999 as double protection
SW-G(config)# interface range fastethernet 0/4 - 24
SW-G(config-if-range)# switchport mode access
SW-G(config-if-range)# switchport access vlan 999
SW-G(config-if-range)# exit
! Repeat on SW-B1, SW-B2, SW-R1, SW-R2


! ════════════════════════════════════════════════════════
! STEP 3: Trunk links between switches
! ════════════════════════════════════════════════════════

! SW-B1 ↔ SW-B2 (Blue LAN — Gi0/2 on SW-B1, Gi0/1 on SW-B2)
SW-B1(config)# interface gigabitethernet 0/2
SW-B1(config-if)# switchport trunk encapsulation dot1q
SW-B1(config-if)# switchport mode trunk
SW-B1(config-if)# switchport trunk allowed vlan 10,20,99
SW-B1(config-if)# switchport trunk native vlan 100    ! non-default native — anti-hopping
SW-B1(config-if)# switchport nonegotiate
SW-B1(config-if)# exit

SW-B2(config)# interface gigabitethernet 0/1
SW-B2(config-if)# switchport trunk encapsulation dot1q
SW-B2(config-if)# switchport mode trunk
SW-B2(config-if)# switchport trunk allowed vlan 10,20,99
SW-B2(config-if)# switchport trunk native vlan 100
SW-B2(config-if)# switchport nonegotiate
SW-B2(config-if)# exit

! SW-R1 ↔ SW-R2 (Red LAN — Gi0/2 on SW-R1, Gi0/1 on SW-R2)
SW-R1(config)# interface gigabitethernet 0/2
SW-R1(config-if)# switchport trunk encapsulation dot1q
SW-R1(config-if)# switchport mode trunk
SW-R1(config-if)# switchport trunk allowed vlan 10,20,99
SW-R1(config-if)# switchport trunk native vlan 100
SW-R1(config-if)# switchport nonegotiate
SW-R1(config-if)# exit

SW-R2(config)# interface gigabitethernet 0/1
SW-R2(config-if)# switchport trunk encapsulation dot1q
SW-R2(config-if)# switchport mode trunk
SW-R2(config-if)# switchport trunk allowed vlan 10,20,99
SW-R2(config-if)# switchport trunk native vlan 100
SW-R2(config-if)# switchport nonegotiate
SW-R2(config-if)# exit

! Verify trunks
SW-B1# show interfaces trunk
! Gi0/2 must show: Mode=on, Encap=802.1q, Status=trunking, VLANs=10,20,99

SW-R1# show interfaces trunk
! Gi0/2 must show trunking — VLANs 10,20,99


! ════════════════════════════════════════════════════════
! STEP 4: STP — control root bridge + harden against rogue switches
! ════════════════════════════════════════════════════════

! In each LAN, the core switch becomes root bridge
! Green: SW-G is root (only one switch — it is root by default, but make it explicit)
SW-G(config)# spanning-tree mode rapid-pvst
SW-G(config)# spanning-tree vlan 10,20,99 priority 4096   ! lower = preferred root

! Blue: SW-B1 is root
SW-B1(config)# spanning-tree mode rapid-pvst
SW-B1(config)# spanning-tree vlan 10,20,99 priority 4096

SW-B2(config)# spanning-tree mode rapid-pvst
SW-B2(config)# spanning-tree vlan 10,20,99 priority 8192  ! secondary root

! Red: SW-R1 is root
SW-R1(config)# spanning-tree mode rapid-pvst
SW-R1(config)# spanning-tree vlan 10,20,99 priority 4096

SW-R2(config)# spanning-tree mode rapid-pvst
SW-R2(config)# spanning-tree vlan 10,20,99 priority 8192  ! secondary root

! PortFast + BPDU Guard on all PC-facing access ports (rogue switch protection)
SW-G(config)# interface range fastethernet 0/1 - 3
SW-G(config-if-range)# spanning-tree portfast
SW-G(config-if-range)# spanning-tree bpduguard enable
SW-G(config-if-range)# exit

SW-B1(config)# interface range fastethernet 0/1 - 3
SW-B1(config-if-range)# spanning-tree portfast
SW-B1(config-if-range)# spanning-tree bpduguard enable
SW-B1(config-if-range)# exit

SW-B2(config)# interface range fastethernet 0/1 - 3
SW-B2(config-if-range)# spanning-tree portfast
SW-B2(config-if-range)# spanning-tree bpduguard enable
SW-B2(config-if-range)# exit

SW-R1(config)# interface range fastethernet 0/1 - 2
SW-R1(config-if-range)# spanning-tree portfast
SW-R1(config-if-range)# spanning-tree bpduguard enable
SW-R1(config-if-range)# exit

SW-R2(config)# interface range fastethernet 0/1 - 4
SW-R2(config-if-range)# spanning-tree portfast
SW-R2(config-if-range)# spanning-tree bpduguard enable
SW-R2(config-if-range)# exit

! Root Guard on uplink-facing ports (stops a downstream device from claiming root)
SW-B1(config)# interface gigabitethernet 0/2
SW-B1(config-if)# spanning-tree guard root     ! SW-B2 must not win root election
SW-B1(config-if)# exit

SW-R1(config)# interface gigabitethernet 0/2
SW-R1(config-if)# spanning-tree guard root     ! SW-R2 must not win root election
SW-R1(config-if)# exit


! ════════════════════════════════════════════════════════
! STEP 5: Port Security — stop MAC flooding attacks
! ════════════════════════════════════════════════════════

! Apply sticky port security on all PC access ports
! Shown for SW-G; repeat pattern on all switches

SW-G(config)# interface fastethernet 0/1
SW-G(config-if)# switchport port-security
SW-G(config-if)# switchport port-security maximum 1
SW-G(config-if)# switchport port-security mac-address sticky
SW-G(config-if)# switchport port-security violation restrict
SW-G(config-if)# exit

SW-G(config)# interface fastethernet 0/2
SW-G(config-if)# switchport port-security
SW-G(config-if)# switchport port-security maximum 1
SW-G(config-if)# switchport port-security mac-address sticky
SW-G(config-if)# switchport port-security violation restrict
SW-G(config-if)# exit

SW-G(config)# interface fastethernet 0/3
SW-G(config-if)# switchport port-security
SW-G(config-if)# switchport port-security maximum 1
SW-G(config-if)# switchport port-security mac-address sticky
SW-G(config-if)# switchport port-security violation restrict
SW-G(config-if)# exit
! Apply the same 6-line block to Fa0/1–3 on SW-B1, SW-B2, Fa0/1–2 on SW-R1, Fa0/1–4 on SW-R2
```

## L2 Verification

```
! Verify VLAN assignments
SW-G# show vlan brief
! VLAN 10: Fa0/1, Fa0/2, Fa0/3
! VLAN 999: Fa0/4–24

! Check trunk is trunking (not desirable/auto)
SW-B1# show interfaces gigabitethernet 0/2 trunk
! Operational Mode: trunk, Encapsulation: 802.1q, Native VLAN: 100

! Verify STP root on each switch
SW-G# show spanning-tree vlan 10
! "This bridge is the root"
SW-B1# show spanning-tree vlan 10
! "This bridge is the root"
SW-R1# show spanning-tree vlan 10
! "This bridge is the root"

! Check port security is active
SW-G# show port-security
SW-G# show port-security interface fastethernet 0/1
! Port Status: Secure-up, Violation Count: 0

! Watch CAM table build after first ping
SW-G# clear mac address-table dynamic
PC-G1> ping 10.1.0.102
SW-G# show mac address-table dynamic
! PC-G1 and PC-G2 MACs now appear on Fa0/1 and Fa0/2 in VLAN 10
```

---

---

# OSI LAYER 3 — NETWORK

---

## What L3 Means in This Topology

Each LAN is a separate /24 subnet. Traffic between Green, Blue, and Red must cross L3 — it goes through the border routers and the WAN cloud. The switch SVIs give each switch a management IP. The routers use static routes (or OSPF for a dynamic version) to teach each other about the other LANs.

**Routing path example — PC-G1 (Green) → PC-R1 (Red):**
```
PC-G1 → SW-G → R-GREEN → [WAN cloud] → R-RED → SW-R1 → PC-R1
  L2        L2       L3                   L3      L2        L2
```

---

## L3 Configuration — SVIs, Default Gateways, Routing

```
! ════════════════════════════════════════════════════════
! STEP 1: Management SVIs on every switch
! ════════════════════════════════════════════════════════

SW-G(config)# interface vlan 99
SW-G(config-if)# description MANAGEMENT-SVI
SW-G(config-if)# ip address 10.1.0.10 255.255.255.0
SW-G(config-if)# no shutdown
SW-G(config-if)# exit
SW-G(config)# ip default-gateway 10.1.0.1

SW-B1(config)# interface vlan 99
SW-B1(config-if)# ip address 10.2.0.10 255.255.255.0
SW-B1(config-if)# no shutdown
SW-B1(config-if)# exit
SW-B1(config)# ip default-gateway 10.2.0.1

SW-B2(config)# interface vlan 99
SW-B2(config-if)# ip address 10.2.0.11 255.255.255.0
SW-B2(config-if)# no shutdown
SW-B2(config-if)# exit
SW-B2(config)# ip default-gateway 10.2.0.1

SW-R1(config)# interface vlan 99
SW-R1(config-if)# ip address 10.3.0.10 255.255.255.0
SW-R1(config-if)# no shutdown
SW-R1(config-if)# exit
SW-R1(config)# ip default-gateway 10.3.0.1

SW-R2(config)# interface vlan 99
SW-R2(config-if)# ip address 10.3.0.11 255.255.255.0
SW-R2(config-if)# no shutdown
SW-R2(config-if)# exit
SW-R2(config)# ip default-gateway 10.3.0.1


! ════════════════════════════════════════════════════════
! STEP 2: VLAN 99 must exist on the trunk so the SVI has a path
! Verify VLAN 99 is allowed on the trunk links
! ════════════════════════════════════════════════════════

SW-B1# show interfaces gigabitethernet 0/2 trunk
! "VLANs allowed and active in management domain: 10,20,99"
! 99 must appear or the management SVI is unreachable from the network


! ════════════════════════════════════════════════════════
! STEP 3: Configure the border routers — LAN and WAN interfaces
! ════════════════════════════════════════════════════════

! R-GREEN
R-GREEN(config)# interface gigabitethernet 0/0
R-GREEN(config-if)# description LAN_Green
R-GREEN(config-if)# ip address 10.1.0.1 255.255.255.0
R-GREEN(config-if)# no shutdown
R-GREEN(config-if)# exit

R-GREEN(config)# interface gigabitethernet 0/1
R-GREEN(config-if)# description WAN_to_Cloud
R-GREEN(config-if)# ip address 172.16.0.1 255.255.255.252
R-GREEN(config-if)# no shutdown
R-GREEN(config-if)# exit

! R-RED
R-RED(config)# interface gigabitethernet 0/0
R-RED(config-if)# description LAN_Red
R-RED(config-if)# ip address 10.3.0.1 255.255.255.0
R-RED(config-if)# no shutdown
R-RED(config-if)# exit

R-RED(config)# interface gigabitethernet 0/1
R-RED(config-if)# description WAN_to_Cloud
R-RED(config-if)# ip address 172.16.0.5 255.255.255.252
R-RED(config-if)# no shutdown
R-RED(config-if)# exit

! R-BLUE
R-BLUE(config)# interface gigabitethernet 0/0
R-BLUE(config-if)# description LAN_Blue
R-BLUE(config-if)# ip address 10.2.0.1 255.255.255.0
R-BLUE(config-if)# no shutdown
R-BLUE(config-if)# exit

R-BLUE(config)# interface gigabitethernet 0/1
R-BLUE(config-if)# description WAN_to_Cloud
R-BLUE(config-if)# ip address 172.16.0.9 255.255.255.252
R-BLUE(config-if)# no shutdown
R-BLUE(config-if)# exit


! ════════════════════════════════════════════════════════
! STEP 4: Static routes — each router learns all three LANs
! ════════════════════════════════════════════════════════

! R-GREEN needs routes to Blue and Red
R-GREEN(config)# ip route 10.2.0.0 255.255.255.0 172.16.0.2   ! to Blue via cloud
R-GREEN(config)# ip route 10.3.0.0 255.255.255.0 172.16.0.2   ! to Red via cloud

! R-RED needs routes to Green and Blue
R-RED(config)# ip route 10.1.0.0 255.255.255.0 172.16.0.6     ! to Green via cloud
R-RED(config)# ip route 10.2.0.0 255.255.255.0 172.16.0.6     ! to Blue via cloud

! R-BLUE needs routes to Green and Red
R-BLUE(config)# ip route 10.1.0.0 255.255.255.0 172.16.0.10   ! to Green via cloud
R-BLUE(config)# ip route 10.3.0.0 255.255.255.0 172.16.0.10   ! to Red via cloud

! NOTE: In GNS3, the cloud device represents the WAN. Configure the cloud-side
! router or use a central hub router (e.g., R-WAN) as the next-hop between all three.
! Adjust 172.16.0.x next-hops to match your actual cloud/WAN device interfaces.


! ════════════════════════════════════════════════════════
! STEP 5: Set PC default gateways (VPCS commands)
! ════════════════════════════════════════════════════════

! Green PCs
PC-G1> ip 10.1.0.101 255.255.255.0 10.1.0.1
PC-G2> ip 10.1.0.102 255.255.255.0 10.1.0.1
PC-G3> ip 10.1.0.103 255.255.255.0 10.1.0.1

! Blue PCs
PC-B1> ip 10.2.0.101 255.255.255.0 10.2.0.1
PC-B2> ip 10.2.0.102 255.255.255.0 10.2.0.1
PC-B3> ip 10.2.0.103 255.255.255.0 10.2.0.1
PC-B4> ip 10.2.0.104 255.255.255.0 10.2.0.1
PC-B5> ip 10.2.0.105 255.255.255.0 10.2.0.1
PC-B6> ip 10.2.0.106 255.255.255.0 10.2.0.1

! Red PCs
PC-R1> ip 10.3.0.101 255.255.255.0 10.3.0.1
PC-R2> ip 10.3.0.102 255.255.255.0 10.3.0.1
PC-R3> ip 10.3.0.103 255.255.255.0 10.3.0.1
PC-R4> ip 10.3.0.104 255.255.255.0 10.3.0.1
PC-R5> ip 10.3.0.105 255.255.255.0 10.3.0.1
PC-R6> ip 10.3.0.106 255.255.255.0 10.3.0.1


! ════════════════════════════════════════════════════════
! STEP 6: ACLs — restrict inter-LAN traffic (L3 security)
! ════════════════════════════════════════════════════════

! Example: Green LAN can reach Blue LAN but NOT Red LAN
R-GREEN(config)# ip access-list extended GREEN_OUT
R-GREEN(config-ext-nacl)# permit ip 10.1.0.0 0.0.0.255 10.2.0.0 0.0.0.255
R-GREEN(config-ext-nacl)# deny ip 10.1.0.0 0.0.0.255 10.3.0.0 0.0.0.255
R-GREEN(config-ext-nacl)# permit ip any any
R-GREEN(config-ext-nacl)# exit
R-GREEN(config)# interface gigabitethernet 0/0
R-GREEN(config-if)# ip access-group GREEN_OUT in
R-GREEN(config-if)# exit
```

## L3 Verification

```
! Check all router interfaces are up/up with correct IPs
R-GREEN# show ip interface brief
! Gi0/0  10.1.0.1    up  up
! Gi0/1  172.16.0.1  up  up

! Check routing table
R-GREEN# show ip route
! C  10.1.0.0/24  via Gi0/0
! S  10.2.0.0/24  via 172.16.0.2
! S  10.3.0.0/24  via 172.16.0.2

! Ping from R-GREEN to R-RED
R-GREEN# ping 172.16.0.5
! Must succeed (direct WAN link)

! Ping cross-LAN from R-GREEN to R-RED's LAN-side IP
R-GREEN# ping 10.3.0.1
! Must succeed if static routes are correct

! Ping from PC-G1 to PC-R1 (full cross-LAN test)
PC-G1> ping 10.3.0.101
! Hop path: SW-G → R-GREEN → cloud → R-RED → SW-R1 → PC-R1

! Check ARP on routers
R-GREEN# show arp
! 10.1.0.101  → PC-G1 MAC on Gi0/0

! Ping switch management SVIs
R-GREEN# ping 10.1.0.10
! SW-G VLAN 99 SVI — must be reachable for SSH management
```

---

---

# OSI LAYER 4 — TRANSPORT

---

## What L4 Means in This Topology

TCP and UDP power the management and services running on these devices. SSH (TCP/22) is used to manage every switch. DHCP (UDP/67–68) assigns IPs to PCs. ACLs applied at L4 on the routers enforce which services are permitted between LANs.

---

## L4 Configuration — DHCP, ACLs, SSH Port Policy

```
! ════════════════════════════════════════════════════════
! STEP 1: DHCP server on each border router for its LAN
! ════════════════════════════════════════════════════════

! R-GREEN DHCP for Green LAN
R-GREEN(config)# ip dhcp excluded-address 10.1.0.1 10.1.0.20
R-GREEN(config)# ip dhcp pool GREEN_USERS
R-GREEN(dhcp-config)# network 10.1.0.0 255.255.255.0
R-GREEN(dhcp-config)# default-router 10.1.0.1
R-GREEN(dhcp-config)# dns-server 8.8.8.8
R-GREEN(dhcp-config)# domain-name green.lab
R-GREEN(dhcp-config)# lease 1
R-GREEN(dhcp-config)# exit

! R-BLUE DHCP for Blue LAN
R-BLUE(config)# ip dhcp excluded-address 10.2.0.1 10.2.0.20
R-BLUE(config)# ip dhcp pool BLUE_USERS
R-BLUE(dhcp-config)# network 10.2.0.0 255.255.255.0
R-BLUE(dhcp-config)# default-router 10.2.0.1
R-BLUE(dhcp-config)# dns-server 8.8.8.8
R-BLUE(dhcp-config)# domain-name blue.lab
R-BLUE(dhcp-config)# lease 1
R-BLUE(dhcp-config)# exit

! R-RED DHCP for Red LAN
R-RED(config)# ip dhcp excluded-address 10.3.0.1 10.3.0.20
R-RED(config)# ip dhcp pool RED_USERS
R-RED(dhcp-config)# network 10.3.0.0 255.255.255.0
R-RED(dhcp-config)# default-router 10.3.0.1
R-RED(dhcp-config)# dns-server 8.8.8.8
R-RED(dhcp-config)# domain-name red.lab
R-RED(dhcp-config)# lease 1
R-RED(dhcp-config)# exit


! ════════════════════════════════════════════════════════
! STEP 2: DHCP relay on switches (if router is remote)
! Required if the DHCP server is not on the same subnet as the PCs
! ════════════════════════════════════════════════════════

! In this topology each router is the directly connected gateway,
! so relay is only needed if you centralise DHCP on a separate server.
! Example: centralised DHCP server at 10.1.0.50

SW-B1(config)# interface vlan 10
SW-B1(config-if)# ip helper-address 10.1.0.50   ! relay DHCP broadcasts to server
SW-B1(config-if)# exit


! ════════════════════════════════════════════════════════
! STEP 3: Extended ACLs — L4 port-level filtering
! ════════════════════════════════════════════════════════

! Policy: Allow SSH between all LANs for management, block Telnet everywhere
R-GREEN(config)# ip access-list extended INTER_LAN_POLICY
R-GREEN(config-ext-nacl)# remark Allow SSH between all LANs
R-GREEN(config-ext-nacl)# permit tcp 10.0.0.0 0.255.255.255 10.0.0.0 0.255.255.255 eq 22
R-GREEN(config-ext-nacl)# remark Block Telnet everywhere (plaintext — not allowed)
R-GREEN(config-ext-nacl)# deny tcp any any eq 23
R-GREEN(config-ext-nacl)# remark Allow ICMP for troubleshooting
R-GREEN(config-ext-nacl)# permit icmp 10.1.0.0 0.0.0.255 any
R-GREEN(config-ext-nacl)# remark Allow established return traffic
R-GREEN(config-ext-nacl)# permit tcp any any established
R-GREEN(config-ext-nacl)# remark Block everything else inter-LAN by default
R-GREEN(config-ext-nacl)# deny ip 10.1.0.0 0.0.0.255 10.3.0.0 0.0.0.255
R-GREEN(config-ext-nacl)# permit ip any any
R-GREEN(config-ext-nacl)# exit

R-GREEN(config)# interface gigabitethernet 0/0
R-GREEN(config-if)# ip access-group INTER_LAN_POLICY in
R-GREEN(config-if)# exit
```

## L4 Verification

```
! Test DHCP — from VPCS
PC-G1> dhcp
! PC-G1 should get an IP from 10.1.0.21 onwards

! Verify DHCP binding
R-GREEN# show ip dhcp binding
! 10.1.0.21  AABB.CCDD.0001  00:01:00  Automatic

! Check ACL hit counts
R-GREEN# show access-lists INTER_LAN_POLICY
! Each rule shows match count after ping/SSH tests

! Test: SSH from PC-G1 to SW-R1 (should work — TCP/22 is permitted)
PC-G1> ssh -l admin 10.3.0.10

! Test: Telnet should be blocked
PC-G1> telnet 10.3.0.10
! Connection should time out or be refused — ACL deny hit count increments

! Confirm active TCP sessions on switches
SW-G# show tcp brief
! Active SSH sessions appear as ESTAB on port 22
```

---

---

# OSI LAYER 5 — SESSION

---

## What L5 Means in This Topology

SSH sessions to manage the five switches and three routers are Layer 5 concerns. Session lifecycle (timeout, authentication, privilege, disconnect) must be properly configured — an idle session left open on a switch is a security gap.

---

## L5 Configuration — Session Management on All Devices

```
! ════════════════════════════════════════════════════════
! Apply this block to ALL switches and routers:
! SW-G, SW-B1, SW-B2, SW-R1, SW-R2, R-GREEN, R-BLUE, R-RED
! ════════════════════════════════════════════════════════

! Shown here as a template — substitute hostname as needed

SW-G(config)# line console 0
SW-G(config-line)# exec-timeout 30 0
SW-G(config-line)# logging synchronous
SW-G(config-line)# exit

SW-G(config)# line vty 0 15
SW-G(config-line)# transport input ssh           ! no Telnet
SW-G(config-line)# login local
SW-G(config-line)# exec-timeout 10 0             ! auto-logout after 10 min idle
SW-G(config-line)# session-limit 5               ! max 5 concurrent SSH sessions
SW-G(config-line)# exit

! Security banner — warns before anyone logs in
SW-G(config)# banner motd #
***********************************************
*  AUTHORISED ACCESS ONLY                    *
*  Unauthorised access is prohibited and     *
*  all activity is monitored and logged.     *
***********************************************
#

! Create admin users on each device (do not use the same password everywhere in production)
SW-G(config)# username admin privilege 15 secret Admin@Lab2024!
SW-G(config)# username noc    privilege 7  secret Noc@Lab2024!

! Restrict privilege-7 user to specific show commands only
SW-G(config)# privilege exec level 7 show interfaces
SW-G(config)# privilege exec level 7 show ip route
SW-G(config)# privilege exec level 7 show vlan
SW-G(config)# privilege exec level 7 show spanning-tree
SW-G(config)# privilege exec level 7 ping
```

## L5 Verification

```
! Check active sessions
SW-G# show users
! VTY 0: admin  10.1.0.101  Idle: 0:00:02

! Force disconnect a user (incident response)
SW-G# show users                       ! note the line number
SW-G# clear line vty 2                 ! disconnect that specific line

! Test exec-timeout — leave session idle 10 minutes (or temporarily set to 30 seconds)
SW-G(config)# line vty 0 15
SW-G(config-line)# exec-timeout 0 30   ! 30 seconds for test
SW-G(config-line)# exit
! Connect via SSH, do nothing — session drops in 30 seconds

! Verify SSH from SW-G to SW-B1 (inter-switch management)
SW-G# ssh -l admin 10.2.0.10
SW-B1#

! Suspend without closing
! Press Ctrl+Shift+6 then x
SW-G# show sessions
!   Conn  Host           Address
! *   1   10.2.0.10      10.2.0.10
SW-G# 1    ! resume
SW-B1#
```

---

---

# OSI LAYER 6 — PRESENTATION

---

## What L6 Means in This Topology

Credentials must never appear in plaintext. RSA keys power SSH encryption. Config backups must be validated after restore. Every device in this lab needs consistent password hardening — Type 5/8 hashes, no Type 0 or Type 7 on privileged accounts.

---

## L6 Configuration — Encryption, RSA Keys, Password Hardening

```
! ════════════════════════════════════════════════════════
! Apply this block to ALL devices (8 devices total)
! ════════════════════════════════════════════════════════

! Step 1: Enable password encryption for all passwords
SW-G(config)# service password-encryption

! Step 2: Enable secret — use Type 8 (SHA-256) where IOS supports it
SW-G(config)# enable algorithm-type sha256 secret Enable@Lab2024!
! If IOS is older (Packet Tracer uses 12.x), fall back to:
! SW-G(config)# enable secret Enable@Lab2024!   (Type 5 MD5)

! Step 3: User accounts with strong hashing
SW-G(config)# username admin algorithm-type sha256 privilege 15 secret Admin@Lab2024!
! Packet Tracer fallback:
! SW-G(config)# username admin privilege 15 secret Admin@Lab2024!

! Step 4: Generate RSA keys for SSH
SW-G(config)# ip domain-name lab.local
SW-G(config)# crypto key generate rsa modulus 2048
! "The name for the keys will be: SW-G.lab.local"
! Generating... [OK]

! Step 5: Enforce SSHv2 only (SSHv1 is broken)
SW-G(config)# ip ssh version 2
SW-G(config)# ip ssh time-out 60
SW-G(config)# ip ssh authentication-retries 3

! Repeat the full block on:
! SW-B1, SW-B2, SW-R1, SW-R2, R-GREEN, R-BLUE, R-RED
! Change the hostname in domain-name and key name accordingly


! ════════════════════════════════════════════════════════
! Config backup (ASCII encoding — L6 presentation layer)
! ════════════════════════════════════════════════════════

! Backup all running configs to TFTP server at 10.1.0.50
SW-G# copy running-config tftp:
  Address: 10.1.0.50
  Filename: SW-G-backup.cfg

SW-B1# copy running-config tftp:
  Address: 10.1.0.50
  Filename: SW-B1-backup.cfg

! ... repeat for all devices

! Restore (re-parse encoded ASCII → running config)
SW-G# copy tftp: running-config
  Address: 10.1.0.50
  Filename: SW-G-backup.cfg
```

## L6 Verification

```
! Audit: no plaintext passwords should appear
SW-G# show running-config | include password
! Should show only "7 xxxxxxxx" (Type 7) or nothing
! Type 0 plaintext = fail — go back and add service password-encryption

SW-G# show running-config | include secret
! Should show "$1$" (MD5/Type 5) or "$14$" (SHA-256/Type 8)
! These are one-way hashes — cannot be reversed

! Confirm RSA key exists
SW-G# show crypto key mypubkey rsa
! Output shows the public key in Base64 format

! Confirm SSH version
SW-G# show ip ssh
! SSH Enabled - version 2.0
! Authentication timeout: 60 secs
! Authentication retries: 3

! From an external PC — verify encrypted connection
! ssh -l admin 10.1.0.10 -v
! Should show: "kex: host key type: ssh-rsa" and "aes128-ctr" or "aes256-ctr"
```

---

---

# OSI LAYER 7 — APPLICATION

---

## What L7 Means in This Topology

SSH is the primary management application. NTP synchronises all device clocks so logs are timestamped correctly. Syslog sends event data to a central server. SNMP allows the network manager to monitor interface stats, errors, and device health from a single pane. These are the applications that actually run on the switches and routers.

---

## L7 Configuration — SSH, NTP, Syslog, SNMP

```
! ════════════════════════════════════════════════════════
! STEP 1: NTP — synchronise all devices to one source
! ════════════════════════════════════════════════════════

! In a lab without internet — make R-GREEN the NTP master
R-GREEN(config)# ntp master 1
R-GREEN(config)# clock timezone UTC 0

! All switches and other routers sync from R-GREEN
SW-G(config)# ntp server 10.1.0.1
SW-B1(config)# ntp server 10.1.0.1
SW-B2(config)# ntp server 10.1.0.1
SW-R1(config)# ntp server 10.1.0.1
SW-R2(config)# ntp server 10.1.0.1
R-BLUE(config)# ntp server 10.1.0.1
R-RED(config)# ntp server 10.1.0.1

! Add timestamps to all log messages so you can read them
SW-G(config)# service timestamps log datetime msec
SW-G(config)# service timestamps debug datetime msec
! Repeat on all 8 devices


! ════════════════════════════════════════════════════════
! STEP 2: Syslog — centralise logging
! Syslog server at 10.1.0.50 (can be a GNS3 VM running syslog-ng)
! ════════════════════════════════════════════════════════

! Apply to all 8 devices — shown here for SW-G
SW-G(config)# logging host 10.1.0.50
SW-G(config)# logging trap informational       ! severity 0–6 sent to server
SW-G(config)# logging source-interface vlan 99 ! use MGMT IP as source
SW-G(config)# logging buffered 16384 informational  ! keep local buffer too


! ════════════════════════════════════════════════════════
! STEP 3: SNMP v2c — monitoring
! ════════════════════════════════════════════════════════

! Replace 'public' with a non-default community string
! Apply to all 8 devices

SW-G(config)# snmp-server community N3tw0rkM0n RO     ! read-only monitoring
SW-G(config)# snmp-server community N3tw0rkWr RW      ! read-write (keep private)
SW-G(config)# snmp-server location "GNS3 Lab - Green Switch"
SW-G(config)# snmp-server contact "admin@lab.local"
SW-G(config)# snmp-server host 10.1.0.50 version 2c N3tw0rkM0n
SW-G(config)# snmp-server enable traps
SW-G(config)# snmp-server enable traps stp
SW-G(config)# snmp-server enable traps port-security
SW-G(config)# snmp-server enable traps snmp linkdown linkup


! ════════════════════════════════════════════════════════
! STEP 4: Disable insecure L7 services
! ════════════════════════════════════════════════════════

! Apply on all routers and switches
SW-G(config)# no ip http server                ! disable HTTP web GUI (plaintext)
SW-G(config)# no cdp run                       ! optional: disable CDP (leaks topology info)
SW-G(config)# no ip finger                     ! disable finger protocol
SW-G(config)# no service tcp-small-servers     ! disable echo, daytime, chargen
SW-G(config)# no service udp-small-servers
SW-G(config)# no ip bootp server               ! disable BOOTP
SW-G(config)# no ip source-route               ! prevent source routing attacks

! On routers — additional hardening
R-GREEN(config)# no ip proxy-arp               ! prevent ARP spoofing amplification
R-GREEN(config)# no ip directed-broadcast      ! prevent smurf amplification attacks


! ════════════════════════════════════════════════════════
! STEP 5: Confirm SSH works end-to-end (L7 test)
! ════════════════════════════════════════════════════════

! From R-GREEN, SSH to every switch management IP
R-GREEN# ssh -l admin 10.1.0.10    ! SW-G
R-GREEN# ssh -l admin 10.2.0.10    ! SW-B1
R-GREEN# ssh -l admin 10.2.0.11    ! SW-B2
R-GREEN# ssh -l admin 10.3.0.10    ! SW-R1
R-GREEN# ssh -l admin 10.3.0.11    ! SW-R2
```

## L7 Verification

```
! NTP
SW-G# show ntp status
! "Clock is synchronized, stratum 2, reference is 10.1.0.1"
! stratum 2 = SW-G is synced to R-GREEN (stratum 1)

SW-G# show ntp associations
! 10.1.0.1  *  ...  reachable, synced

SW-G# show clock
! *12:34:56.789 UTC Tue Dec 29 2026
! The * confirms the clock is NTP-authoritative

! Syslog
SW-G# show logging
! Syslog logging: enabled (10.1.0.50)
! Trap logging: level informational (6), 42 message lines logged

! SNMP
SW-G# show snmp
! 0 SNMP packets input / output — increments when polled by monitoring tool
SW-G# show snmp community
! Community: N3tw0rkM0n, Privilege: READ ONLY

! SSH active session detail
SW-G# show ssh
! Conn  Version  Encryption  State       Username
!  0    2.0      aes128-ctr  Session started  admin
! Encryption confirms L6 is active; application session is L7

! Disable verification — no Telnet should work
PC-G1> telnet 10.1.0.10
! "Trying 10.1.0.10 ... % Connection refused"  ← correct (SSH-only VTY)

! Full end-to-end test: PC in one LAN SSHing to a switch in another LAN
! This exercises all 7 OSI layers simultaneously:
PC-G1> ssh -l admin 10.3.0.10
! L1: copper signal ──── L2: Ethernet frame ──── L3: IP route across WAN
! L4: TCP port 22 ──── L5: SSH session opened ──── L6: AES encryption
! L7: SSH application prompt appears on SW-R1
```

---

---

# FULL TOPOLOGY BRING-UP SEQUENCE

---

## Order of Operations — Paste in This Sequence

Follow this order on every device so dependencies are satisfied before testing.

```
ORDER   DEVICE(S)              WHAT YOU ARE DOING                   OSI LAYER
──────  ─────────────────────  ───────────────────────────────────  ─────────
  1     All switches           Physical port speed/duplex/shutdown  L1
  2     All switches           VLAN database creation               L2
  3     All switches           Access port VLAN assignment + DTP    L2
  4     All switches           Trunk configuration                   L2
  5     All switches           STP mode + root priority             L2
  6     All switches           PortFast + BPDU Guard on access      L2
  7     All switches           Root Guard on downlinks              L2
  8     All switches           Port security (sticky MAC)           L2
  9     All switches           Management SVI + default-gateway     L3
 10     All routers            LAN + WAN interface IPs              L3
 11     All routers            Static routes between LANs           L3
 12     All PCs                Default gateway + IP assignment      L3
 13     All routers            DHCP pools per LAN                   L4
 14     All routers            Extended ACLs (L4 port policy)       L4
 15     All devices            VTY session config + exec-timeout    L5
 16     All devices            Banners + privilege levels           L5
 17     All devices            service password-encryption          L6
 18     All devices            enable secret + username secret      L6
 19     All devices            ip domain-name + RSA key generation  L6
 20     All devices            ip ssh version 2 + timeouts          L6
 21     R-GREEN                ntp master 1                         L7
 22     All other devices      ntp server 10.1.0.1                  L7
 23     All devices            logging host + timestamps            L7
 24     All devices            snmp-server community + traps        L7
 25     All devices            Disable insecure services            L7
```

---

---

# SECURITY SUMMARY — WHAT IS HARDENED AND WHY

---

| Layer | Threat                    | Defence Applied                                     |
|-------|--------------------------|-----------------------------------------------------|
| L1    | Rogue device connects     | Unused ports shutdown + assigned to VLAN 999        |
| L2    | MAC flooding (CAM attack) | Port security: sticky, max 1, violation restrict    |
| L2    | VLAN hopping              | Native VLAN 100 (not 1), unused ports in VLAN 999   |
| L2    | Rogue switch wins STP     | BPDU Guard on access ports, Root Guard on downlinks |
| L2    | DTP trunk negotiation     | `switchport nonegotiate` on all ports               |
| L3    | Unauthorised cross-LAN    | ACLs on router LAN interfaces (inbound)             |
| L3    | IP source routing         | `no ip source-route` on routers                     |
| L3    | Directed broadcast/smurf  | `no ip directed-broadcast` on routers               |
| L4    | Telnet (cleartext)        | ACL denies TCP/23, VTY `transport input ssh`        |
| L5    | Idle sessions left open   | `exec-timeout 10 0` on all VTY lines                |
| L5    | Unlimited sessions        | `session-limit 5` on VTY                            |
| L6    | Plaintext passwords       | `service password-encryption`, enable secret Type 5/8 |
| L6    | Weak SSH keys             | RSA 2048-bit, `ip ssh version 2`                    |
| L7    | HTTP web GUI              | `no ip http server` on all devices                  |
| L7    | CDP topology leakage      | `no cdp run` on edge/border devices                 |
| L7    | Brute-force SSH login     | `ip ssh authentication-retries 3`, `ip ssh time-out 60` |
| L7    | Community string "public" | Replaced with custom community string               |

---

---

# FULL END-TO-END VERIFICATION CHECKLIST

---

```
! ── L1 ──────────────────────────────────────────────────────────────────────
[ ] SW-G# show interfaces status          → all PC ports: connected, a-full, a-100
[ ] SW-B1# show interfaces gi0/2 status   → connected, full, 1000
[ ] All unused ports:                     → disabled

! ── L2 ──────────────────────────────────────────────────────────────────────
[ ] SW-G# show vlan brief                 → VLAN 10 has Fa0/1–3, VLAN 999 has rest
[ ] SW-B1# show interfaces trunk          → Gi0/2 trunking, VLANs 10,20,99 active
[ ] SW-R1# show spanning-tree vlan 10     → "This bridge is the root"
[ ] SW-B2# show spanning-tree vlan 10     → Gi0/1 role=Root, state=FWD
[ ] SW-G# show port-security             → all 3 ports Secure-up, Violation Count: 0

! ── L3 ──────────────────────────────────────────────────────────────────────
[ ] R-GREEN# show ip interface brief      → Gi0/0 and Gi0/1 both up/up
[ ] R-GREEN# show ip route                → S 10.2.0.0, S 10.3.0.0 present
[ ] PC-G1> ping 10.1.0.102                → same-LAN ping works (L2 switching)
[ ] PC-G1> ping 10.2.0.101                → cross-LAN ping works (L3 routing)
[ ] PC-G1> ping 10.3.0.101                → cross-WAN ping works (R-GREEN → R-RED)
[ ] R-GREEN# ping 10.1.0.10               → SW-G MGMT SVI reachable

! ── L4 ──────────────────────────────────────────────────────────────────────
[ ] PC-G1> dhcp                           → gets IP from 10.1.0.21 onwards
[ ] R-GREEN# show ip dhcp binding         → PC-G1 MAC bound to IP
[ ] PC-G1> telnet 10.3.0.10              → blocked (ACL hit count increments)
[ ] PC-G1> ssh -l admin 10.3.0.10        → succeeds (TCP/22 permitted)

! ── L5 ──────────────────────────────────────────────────────────────────────
[ ] SW-G# show users                      → active SSH sessions visible
[ ] Banner appears on SSH login           → "AUTHORISED ACCESS ONLY" message
[ ] Leave session idle 10 min             → auto-disconnected (exec-timeout)
[ ] SW-G# clear line vty 1               → manual disconnect works

! ── L6 ──────────────────────────────────────────────────────────────────────
[ ] SW-G# show run | include password     → Type 7 only, no plaintext Type 0
[ ] SW-G# show run | include secret       → $1$ or $14$ hashes present
[ ] SW-G# show crypto key mypubkey rsa    → 2048-bit RSA key exists
[ ] SW-G# show ip ssh                     → "version 2.0, timeout 60, retries 3"

! ── L7 ──────────────────────────────────────────────────────────────────────
[ ] SW-G# show ntp status                 → "Clock is synchronized, stratum 2"
[ ] SW-G# show clock                      → timestamp matches real time (*)
[ ] SW-G# show logging                    → messages going to 10.1.0.50
[ ] SW-G# show snmp community             → N3tw0rkM0n RO (not "public")
[ ] PC-G1> http://10.1.0.10              → connection refused (no ip http server)
[ ] From all 8 devices: ssh to each other → all succeed with encrypted session
```

---

> **Diagram reference:** The image shows three colour-coded LANs (green left, blue bottom, red right)
> connected through a central WAN cloud symbol.
> Green and Red each have a router (circled icon), a core switch, and directly connected PCs.
> Red additionally has a second (access) switch creating a two-tier hierarchy.
> Blue has a core switch connected to both a router and a second access switch, with PCs at both levels.
> This lab implements that exact topology with full OSI-layer-by-layer security hardening.


---

---

# ══════════════════════════════════════════════════════════════
# WEAKNESS AUDIT — FOUND BY ANALYZING THE DIAGRAM
# Full hands-on fixes for every gap
# ══════════════════════════════════════════════════════════════

---

## HOW THE WEAKNESSES WERE FOUND

The diagram shows three LANs (Green, Blue, Red) connected through a WAN cloud. Reading it carefully reveals 14 structural gaps that the original configuration left completely undefended. Each weakness below names the exact part of the diagram it comes from, explains what an attacker can do with it, and provides the full CLI fix with before/after verification.

---

```
WEAKNESS MAP — WHAT THE DIAGRAM EXPOSES
════════════════════════════════════════════════════════════
 #   Layer  Attack surface                     Risk level
────────────────────────────────────────────────────────────
 W1   L2    No DHCP Snooping on any switch     CRITICAL
 W2   L2    No Dynamic ARP Inspection (DAI)    CRITICAL
 W3   L2    No IP Source Guard (IPSG)          HIGH
 W4   L2    VTP in default server mode         CRITICAL
 W5   L2    CDP running on all ports           MEDIUM
 W6   L2    No Storm Control on PC ports       HIGH
 W7   L2    No errdisable auto-recovery        MEDIUM
 W8   L3    Management VLAN in user subnet     HIGH
 W9   L3    WAN interfaces have no inbound ACL HIGH
W10   L3    No routing protocol authentication MEDIUM
W11   L3    No static route tracking/failover  MEDIUM
W12   L4    No login brute-force throttle      HIGH
W13   L5    No AAA — authentication unlogged   HIGH
W14   L7    SNMP v2c (cleartext community)     HIGH
════════════════════════════════════════════════════════════
```

---

---

# WEAKNESS 1 — NO DHCP SNOOPING (CRITICAL)

---

## What the diagram shows

Every PC connects to a switch with no filtering between them. Any PC in Green, Blue, or Red LAN can run a rogue DHCP server and answer DHCP requests before the real router does. The attacker's DHCP reply sets its own IP as the default gateway — every new PC will route all traffic through the attacker's machine.

## What was missing

The original config listed "Rogue DHCP" as a threat in the L2 section but added zero commands to stop it. No switch had `ip dhcp snooping` configured.

## The Attack (simulate it to understand it)

```
! On any PC — run a fake DHCP server (concept only, in GNS3 use a Linux VM):
! The fake server replies faster than R-GREEN with:
!   default-router = 10.1.0.200 (attacker's IP)
!   dns-server = 10.1.0.200    (attacker's DNS — DNS poisoning)
! All new PCs get the attacker as their gateway → man-in-the-middle
```

## Fix — DHCP Snooping on ALL switches

```
! ════════════════════════════════════════════════════════
! DHCP SNOOPING — apply to every switch in the lab
! Rule: ONLY the uplink port toward the real DHCP server is trusted.
!       Every PC-facing port is untrusted (cannot send DHCP offers/acks).
! ════════════════════════════════════════════════════════

! ── SW-G (Green LAN) ─────────────────────────────────────
SW-G(config)# ip dhcp snooping                   ! enable globally
SW-G(config)# ip dhcp snooping vlan 10           ! protect VLAN 10 (users)
SW-G(config)# ip dhcp snooping vlan 99           ! protect MGMT VLAN too
SW-G(config)# no ip dhcp snooping information option  ! disable option 82 (causes issues in simple labs)

! Trust ONLY the uplink toward R-GREEN (the real DHCP server)
SW-G(config)# interface gigabitethernet 0/1
SW-G(config-if)# ip dhcp snooping trust          ! DHCP server messages allowed inbound
SW-G(config-if)# exit

! All PC ports are untrusted by default — no extra command needed.
! Rate-limit PC ports to stop DHCP flood attacks (DoS)
SW-G(config)# interface range fastethernet 0/1 - 3
SW-G(config-if-range)# ip dhcp snooping limit rate 10   ! max 10 DHCP packets/sec per port
SW-G(config-if-range)# exit


! ── SW-B1 (Blue LAN core) ────────────────────────────────
SW-B1(config)# ip dhcp snooping
SW-B1(config)# ip dhcp snooping vlan 10
SW-B1(config)# ip dhcp snooping vlan 99
SW-B1(config)# no ip dhcp snooping information option

! Gi0/1 goes to R-BLUE (real DHCP server) — trust it
SW-B1(config)# interface gigabitethernet 0/1
SW-B1(config-if)# ip dhcp snooping trust
SW-B1(config-if)# exit

! Gi0/2 goes to SW-B2 (another switch, not a DHCP server) — do NOT trust
! SW-B2 is downstream; it has no DHCP server. Leave untrusted.
SW-B1(config)# interface range fastethernet 0/1 - 3
SW-B1(config-if-range)# ip dhcp snooping limit rate 10
SW-B1(config-if-range)# exit


! ── SW-B2 (Blue LAN access) ──────────────────────────────
SW-B2(config)# ip dhcp snooping
SW-B2(config)# ip dhcp snooping vlan 10
SW-B2(config)# ip dhcp snooping vlan 99
SW-B2(config)# no ip dhcp snooping information option

! Gi0/1 goes to SW-B1, which passes DHCP upstream to R-BLUE — trust it
SW-B2(config)# interface gigabitethernet 0/1
SW-B2(config-if)# ip dhcp snooping trust
SW-B2(config-if)# exit

SW-B2(config)# interface range fastethernet 0/1 - 3
SW-B2(config-if-range)# ip dhcp snooping limit rate 10
SW-B2(config-if-range)# exit


! ── SW-R1 (Red LAN core) ─────────────────────────────────
SW-R1(config)# ip dhcp snooping
SW-R1(config)# ip dhcp snooping vlan 10
SW-R1(config)# ip dhcp snooping vlan 99
SW-R1(config)# no ip dhcp snooping information option

SW-R1(config)# interface gigabitethernet 0/1
SW-R1(config-if)# ip dhcp snooping trust         ! uplink to R-RED
SW-R1(config-if)# exit

SW-R1(config)# interface range fastethernet 0/1 - 2
SW-R1(config-if-range)# ip dhcp snooping limit rate 10
SW-R1(config-if-range)# exit


! ── SW-R2 (Red LAN access) ───────────────────────────────
SW-R2(config)# ip dhcp snooping
SW-R2(config)# ip dhcp snooping vlan 10
SW-R2(config)# ip dhcp snooping vlan 99
SW-R2(config)# no ip dhcp snooping information option

SW-R2(config)# interface gigabitethernet 0/1
SW-R2(config-if)# ip dhcp snooping trust         ! uplink to SW-R1
SW-R2(config-if)# exit

SW-R2(config)# interface range fastethernet 0/1 - 4
SW-R2(config-if-range)# ip dhcp snooping limit rate 10
SW-R2(config-if-range)# exit
```

## W1 Verification

```
! Check snooping is enabled and VLANs are protected
SW-G# show ip dhcp snooping
! DHCP snooping is enabled
! DHCP snooping is configured on the following VLANs: 10,99
! Insertion of option 82: NO

SW-G# show ip dhcp snooping binding
! After PCs send DHCP requests, the snooping table fills:
! MacAddress         IpAddress    Lease(sec)  Type    VLAN  Interface
! AA:BB:CC:DD:EE:01  10.1.0.21   86400       dhcp-snooping  10  Fa0/1

! Simulate attack — connect a rogue DHCP server to Fa0/2:
! The switch will drop its DHCP OFFER because Fa0/2 is untrusted.
SW-G# show ip dhcp snooping statistics
! Forwarded: N   Dropped: N  ← dropped packets = rogue DHCP blocked
```

---

---

# WEAKNESS 2 — NO DYNAMIC ARP INSPECTION (CRITICAL)

---

## What the diagram shows

PCs connect directly to switches with no ARP validation. ARP has no authentication — any PC can broadcast "10.1.0.1 is at MY-MAC" and all other PCs on the VLAN will update their ARP cache. The attacker now sits in the middle of every conversation. This works across all three LANs in the diagram.

## What was missing

The original config disabled proxy-ARP on routers but did nothing on the switches where the actual ARP traffic flows between PCs.

## The Attack (Gratuitous ARP poisoning)

```
! An attacker on PC-G2 sends a gratuitous ARP:
!   "10.1.0.1 (the router) is at AA:BB:CC:ATTACKER:MAC"
! All PCs on VLAN 10 update their ARP cache.
! PC-G1 now sends all traffic to the attacker instead of R-GREEN.
! Attacker forwards it on (man-in-the-middle) or drops it (denial of service).
```

## Fix — DAI on all switches (requires DHCP Snooping binding table from W1)

```
! ════════════════════════════════════════════════════════
! DYNAMIC ARP INSPECTION (DAI)
! DAI uses the DHCP Snooping binding table to validate ARP.
! A port that sends an ARP with a MAC/IP not in the snooping table
! is immediately err-disabled (shutdown).
! MUST configure DHCP Snooping (W1) first — DAI reads its binding table.
! ════════════════════════════════════════════════════════

! ── SW-G ─────────────────────────────────────────────────
SW-G(config)# ip arp inspection vlan 10          ! inspect ARP on VLAN 10
SW-G(config)# ip arp inspection vlan 99          ! inspect management VLAN too

! Uplink to R-GREEN is trusted (the router's ARP is not in snooping table)
SW-G(config)# interface gigabitethernet 0/1
SW-G(config-if)# ip arp inspection trust
SW-G(config-if)# exit

! Rate-limit ARP on PC ports — stop ARP flood / DoS
SW-G(config)# interface range fastethernet 0/1 - 3
SW-G(config-if-range)# ip arp inspection limit rate 100  ! max 100 ARP/sec
SW-G(config-if-range)# exit

! ── SW-B1 ────────────────────────────────────────────────
SW-B1(config)# ip arp inspection vlan 10
SW-B1(config)# ip arp inspection vlan 99

SW-B1(config)# interface gigabitethernet 0/1
SW-B1(config-if)# ip arp inspection trust        ! uplink to R-BLUE
SW-B1(config-if)# exit

! NOTE: Gi0/2 (to SW-B2) is intentionally NOT trusted
! SW-B2 is downstream; its PCs must still pass DAI validation
SW-B1(config)# interface range fastethernet 0/1 - 3
SW-B1(config-if-range)# ip arp inspection limit rate 100
SW-B1(config-if-range)# exit

! ── SW-B2 ────────────────────────────────────────────────
SW-B2(config)# ip arp inspection vlan 10
SW-B2(config)# ip arp inspection vlan 99

SW-B2(config)# interface gigabitethernet 0/1
SW-B2(config-if)# ip arp inspection trust        ! uplink to SW-B1
SW-B2(config-if)# exit

SW-B2(config)# interface range fastethernet 0/1 - 3
SW-B2(config-if-range)# ip arp inspection limit rate 100
SW-B2(config-if-range)# exit

! ── SW-R1 ────────────────────────────────────────────────
SW-R1(config)# ip arp inspection vlan 10
SW-R1(config)# ip arp inspection vlan 99

SW-R1(config)# interface gigabitethernet 0/1
SW-R1(config-if)# ip arp inspection trust        ! uplink to R-RED
SW-R1(config-if)# exit

SW-R1(config)# interface range fastethernet 0/1 - 2
SW-R1(config-if-range)# ip arp inspection limit rate 100
SW-R1(config-if-range)# exit

! ── SW-R2 ────────────────────────────────────────────────
SW-R2(config)# ip arp inspection vlan 10
SW-R2(config)# ip arp inspection vlan 99

SW-R2(config)# interface gigabitethernet 0/1
SW-R2(config-if)# ip arp inspection trust        ! uplink to SW-R1
SW-R2(config-if)# exit

SW-R2(config)# interface range fastethernet 0/1 - 4
SW-R2(config-if-range)# ip arp inspection limit rate 100
SW-R2(config-if-range)# exit
```

## W2 Verification

```
! Check DAI is enabled on the right VLANs
SW-G# show ip arp inspection
! Dynamic ARP Inspection is enabled
! Vlan    Configuration    Operation
!  10     Enabled          Active
!  99     Enabled          Active

! Check which ports are trusted vs untrusted
SW-G# show ip arp inspection interfaces
! Interface    Trust State  Rate (pps)
! Fa0/1        Untrusted    100
! Fa0/2        Untrusted    100
! Fa0/3        Untrusted    100
! Gi0/1        Trusted      None

! Simulate attack — send a gratuitous ARP from PC-G2 claiming to be 10.1.0.1:
! (use a Linux VM: arping -U -s 10.1.0.1 10.1.0.1 -I eth0)
! DAI drops it and logs it:
SW-G# show ip arp inspection statistics
! Forwarded: N  Dropped: N (drop count increments for spoofed ARP)
! The attacker's port goes err-disabled after the rate limit is exceeded.
```

---

---

# WEAKNESS 3 — NO IP SOURCE GUARD (HIGH)

---

## What the diagram shows

A PC can manually set any source IP it wants. Without IP Source Guard, a PC-G1 assigned 10.1.0.101 by DHCP can change its IP to 10.1.0.1 (the router) or 10.3.0.101 (a Red LAN PC) and send packets that appear to come from those addresses — bypassing all IP-based ACLs.

## Fix — IP Source Guard on all PC access ports

```
! ════════════════════════════════════════════════════════
! IP SOURCE GUARD (IPSG)
! Uses the DHCP Snooping binding table (W1 must be done first).
! Only allows a port to send IP packets whose source IP+MAC
! matches the snooping entry for that port. All others dropped.
! ════════════════════════════════════════════════════════

! ── SW-G ─────────────────────────────────────────────────
SW-G(config)# interface range fastethernet 0/1 - 3
SW-G(config-if-range)# ip verify source          ! enable IPSG — filter by IP only
! For even tighter control (IP + MAC must both match):
! SW-G(config-if-range)# ip verify source port-security
SW-G(config-if-range)# exit

! ── SW-B1 — PC ports ─────────────────────────────────────
SW-B1(config)# interface range fastethernet 0/1 - 3
SW-B1(config-if-range)# ip verify source
SW-B1(config-if-range)# exit

! ── SW-B2 — PC ports ─────────────────────────────────────
SW-B2(config)# interface range fastethernet 0/1 - 3
SW-B2(config-if-range)# ip verify source
SW-B2(config-if-range)# exit

! ── SW-R1 — PC ports ─────────────────────────────────────
SW-R1(config)# interface range fastethernet 0/1 - 2
SW-R1(config-if-range)# ip verify source
SW-R1(config-if-range)# exit

! ── SW-R2 — PC ports ─────────────────────────────────────
SW-R2(config)# interface range fastethernet 0/1 - 4
SW-R2(config-if-range)# ip verify source
SW-R2(config-if-range)# exit
```

## W3 Verification

```
SW-G# show ip verify source
! Interface  Filter-type  Filter-mode  IP-address    Mac-address    Vlan
! Fa0/1      ip           active       10.1.0.21     --             10
! Fa0/2      ip           active       10.1.0.22     --             10
! Fa0/3      ip           active       10.1.0.23     --             10

! Test: change PC-G1's IP to 10.1.0.200 (not in snooping table)
PC-G1> ip 10.1.0.200 255.255.255.0 10.1.0.1
PC-G1> ping 10.1.0.102
! Ping fails — IPSG drops the packet because 10.1.0.200 has no binding
! Restore: PC-G1> dhcp  (get back a valid IP)
! Ping now works again — IPSG allows traffic from the DHCP-assigned IP
```

---

---

# WEAKNESS 4 — VTP IN DEFAULT SERVER MODE (CRITICAL)

---

## What the diagram shows

Every switch in the diagram is connected to other switches via trunk links. VTP (VLAN Trunking Protocol) is running in default **server** mode on all of them. If an attacker plugs in a switch with a higher VTP revision number and the same domain name, all switches in the topology will accept its VLAN database — overwriting every VLAN. All PCs drop to VLAN 1. The entire network goes dark.

## What was missing

The original config set VTP mode transparent only as an instruction for SW-B1 indirectly (via the Day 5 reference doc). The hands-on file has zero VTP commands.

## Fix — Lock VTP to transparent mode on all switches

```
! ════════════════════════════════════════════════════════
! VTP HARDENING — apply to ALL 5 switches
! Transparent mode: each switch manages its own VLANs locally.
! No switch can wipe another switch's VLAN database.
! ════════════════════════════════════════════════════════

SW-G(config)# vtp mode transparent
SW-G(config)# vtp domain ISOLATED          ! meaningless name — prevents domain-match
SW-G(config)# vtp version 2

SW-B1(config)# vtp mode transparent
SW-B1(config)# vtp domain ISOLATED
SW-B1(config)# vtp version 2

SW-B2(config)# vtp mode transparent
SW-B2(config)# vtp domain ISOLATED
SW-B2(config)# vtp version 2

SW-R1(config)# vtp mode transparent
SW-R1(config)# vtp domain ISOLATED
SW-R1(config)# vtp version 2

SW-R2(config)# vtp mode transparent
SW-R2(config)# vtp domain ISOLATED
SW-R2(config)# vtp version 2
```

## W4 Verification

```
SW-G# show vtp status
! VTP Version capable          : 1 to 3
! VTP version running          : 2
! VTP Domain Name              : ISOLATED
! VTP Pruning Mode             : Disabled
! VTP Operating Mode           : Transparent   ← must say Transparent
! Configuration Revision       : 0             ← stays 0 in transparent mode

! Connect a rogue switch with revision 999 and domain ISOLATED
! In transparent mode, SW-G ignores the rogue advertisement completely.
! VLAN database on SW-G is unchanged.
SW-G# show vlan brief                        ! all 5 VLANs still present
```

---

---

# WEAKNESS 5 — CDP RUNNING ON ALL PORTS (MEDIUM)

---

## What the diagram shows

By default CDP broadcasts every 60 seconds on every port — to PCs and switches alike. Any PC on a switch port receives CDP frames containing: device hostname, platform (e.g. "WS-C2960"), IOS version, all interface IP addresses, native VLAN, VTP domain. This is a free reconnaissance gift to any attacker on the wire.

## Fix — Disable CDP globally; re-enable only on trusted switch-to-switch ports

```
! ════════════════════════════════════════════════════════
! CDP HARDENING — apply to ALL devices
! Disable globally first, then selectively re-enable
! only on switch uplinks where you actually want topology info.
! ════════════════════════════════════════════════════════

! ── All Switches ─────────────────────────────────────────
SW-G(config)# no cdp run                     ! disable CDP globally on SW-G

! If you want CDP only on the uplink to R-GREEN (for GNS3 visibility):
SW-G(config)# cdp run                        ! re-enable globally
SW-G(config)# interface range fastethernet 0/1 - 3
SW-G(config-if-range)# no cdp enable         ! disable on all PC ports
SW-G(config-if-range)# exit
! Gi0/1 (uplink to router) keeps CDP enabled by default after cdp run

! Apply the same pattern — disable on all PC-facing ports:
SW-B1(config)# cdp run
SW-B1(config)# interface range fastethernet 0/1 - 3
SW-B1(config-if-range)# no cdp enable
SW-B1(config-if-range)# exit

SW-B2(config)# cdp run
SW-B2(config)# interface range fastethernet 0/1 - 3
SW-B2(config-if-range)# no cdp enable
SW-B2(config-if-range)# exit

SW-R1(config)# cdp run
SW-R1(config)# interface range fastethernet 0/1 - 2
SW-R1(config-if-range)# no cdp enable
SW-R1(config-if-range)# exit

SW-R2(config)# cdp run
SW-R2(config)# interface range fastethernet 0/1 - 4
SW-R2(config-if-range)# no cdp enable
SW-R2(config-if-range)# exit

! ── All Routers — disable CDP on WAN-facing interfaces ───
R-GREEN(config)# interface gigabitethernet 0/1
R-GREEN(config-if)# no cdp enable           ! WAN port — do not advertise to cloud
R-GREEN(config-if)# exit

R-BLUE(config)# interface gigabitethernet 0/1
R-BLUE(config-if)# no cdp enable
R-BLUE(config-if)# exit

R-RED(config)# interface gigabitethernet 0/1
R-RED(config-if)# no cdp enable
R-RED(config-if)# exit
```

## W5 Verification

```
! PC-G1 should receive NO CDP frames
! Confirm CDP is disabled on the PC-facing port:
SW-G# show cdp interface fastethernet 0/1
! "CDP is not enabled on FastEthernet0/1"

! Confirm CDP still works on the uplink (for lab troubleshooting)
SW-G# show cdp neighbors
! R-GREEN should appear (via Gi0/1) if cdp run is active

! Confirm WAN port is silent
R-GREEN# show cdp interface gigabitethernet 0/1
! "CDP is not enabled on GigabitEthernet0/1"
```

---

---

# WEAKNESS 6 — NO STORM CONTROL ON PC PORTS (HIGH)

---

## What the diagram shows

Each LAN has multiple PCs directly connected to switches with no rate limit on broadcast or multicast. A single infected or misconfigured PC can generate a broadcast storm that floods the entire VLAN — saturating switch CPU, starving all other PCs of bandwidth. The Blue LAN with 6 PCs across 2 switches is especially exposed because a storm on SW-B2 floods up the trunk to SW-B1 and into every VLAN.

## Fix — Storm Control on all PC-facing access ports

```
! ════════════════════════════════════════════════════════
! STORM CONTROL
! Limits the percentage of interface bandwidth that
! broadcast / multicast / unicast flood can consume.
! action shutdown = port goes err-disabled when threshold crossed.
! ════════════════════════════════════════════════════════

! ── SW-G ─────────────────────────────────────────────────
SW-G(config)# interface range fastethernet 0/1 - 3
SW-G(config-if-range)# storm-control broadcast level 20.00    ! shut at 20% BW
SW-G(config-if-range)# storm-control multicast level 20.00
SW-G(config-if-range)# storm-control unicast level 80.00      ! unknown unicast flood
SW-G(config-if-range)# storm-control action shutdown          ! err-disable the offending port
SW-G(config-if-range)# storm-control action trap              ! send SNMP trap + syslog
SW-G(config-if-range)# exit

! ── SW-B1 ────────────────────────────────────────────────
SW-B1(config)# interface range fastethernet 0/1 - 3
SW-B1(config-if-range)# storm-control broadcast level 20.00
SW-B1(config-if-range)# storm-control multicast level 20.00
SW-B1(config-if-range)# storm-control unicast level 80.00
SW-B1(config-if-range)# storm-control action shutdown
SW-B1(config-if-range)# storm-control action trap
SW-B1(config-if-range)# exit

! ── SW-B2 ────────────────────────────────────────────────
SW-B2(config)# interface range fastethernet 0/1 - 3
SW-B2(config-if-range)# storm-control broadcast level 20.00
SW-B2(config-if-range)# storm-control multicast level 20.00
SW-B2(config-if-range)# storm-control unicast level 80.00
SW-B2(config-if-range)# storm-control action shutdown
SW-B2(config-if-range)# storm-control action trap
SW-B2(config-if-range)# exit

! ── SW-R1 ────────────────────────────────────────────────
SW-R1(config)# interface range fastethernet 0/1 - 2
SW-R1(config-if-range)# storm-control broadcast level 20.00
SW-R1(config-if-range)# storm-control multicast level 20.00
SW-R1(config-if-range)# storm-control unicast level 80.00
SW-R1(config-if-range)# storm-control action shutdown
SW-R1(config-if-range)# storm-control action trap
SW-R1(config-if-range)# exit

! ── SW-R2 ────────────────────────────────────────────────
SW-R2(config)# interface range fastethernet 0/1 - 4
SW-R2(config-if-range)# storm-control broadcast level 20.00
SW-R2(config-if-range)# storm-control multicast level 20.00
SW-R2(config-if-range)# storm-control unicast level 80.00
SW-R2(config-if-range)# storm-control action shutdown
SW-R2(config-if-range)# storm-control action trap
SW-R2(config-if-range)# exit
```

## W6 Verification

```
SW-G# show storm-control fastethernet 0/1
! Interface   Filter State   Upper     Lower     Current
! ---------   ------------   -----     -----     -------
! Fa0/1       Forwarding     20.00%    20.00%    0.01%
! Fa0/1 Multicast Forwarding 20.00%    20.00%    0.00%

! Simulate a broadcast storm (concept only — in GNS3 use hping3 on a Linux VM):
! hping3 --flood --rand-source -a 255.255.255.255 eth0
! When broadcast exceeds 20% of Fa0/1 bandwidth:
SW-G# show interfaces status | include err
! Fa0/1  err-disabled  ← storm suppressed, port shut

SW-G# show storm-control fastethernet 0/1
! Filter State: Shutdown   ← action triggered
```

---

---

# WEAKNESS 7 — NO ERRDISABLE AUTO-RECOVERY (MEDIUM)

---

## What the diagram shows

BPDU Guard (rogue switch protection) and Storm Control (W6) both err-disable ports when triggered. Without auto-recovery, a legitimate PC whose port was accidentally err-disabled (e.g. a PC rebooted and briefly sent a BPDU during NIC init) stays down permanently until an admin manually cycles the port. In a large lab this creates unnecessary outages.

## Fix — Configure errdisable recovery for each cause

```
! ════════════════════════════════════════════════════════
! ERRDISABLE AUTO-RECOVERY — apply to ALL switches
! Each cause recovers independently after the interval.
! Recovery interval: 300 seconds (5 minutes).
! ════════════════════════════════════════════════════════

! Apply to all switches — shown here for SW-G; repeat on SW-B1, SW-B2, SW-R1, SW-R2

SW-G(config)# errdisable recovery cause bpduguard         ! auto-recover BPDU Guard shutdowns
SW-G(config)# errdisable recovery cause security-violation ! auto-recover port-security violations
SW-G(config)# errdisable recovery cause storm-control     ! auto-recover storm shutdowns
SW-G(config)# errdisable recovery cause arp-inspection    ! auto-recover DAI violations
SW-G(config)# errdisable recovery cause dhcp-rate-limit   ! auto-recover DHCP flood blocks
SW-G(config)# errdisable recovery interval 300            ! check every 300 sec (5 min)

! Same 6 lines on SW-B1, SW-B2, SW-R1, SW-R2
```

## W7 Verification

```
SW-G# show errdisable recovery
! Errdisable Reason            Timer Status
! ────────────────────────────────────────────
! bpduguard                    Enabled
! security-violation           Enabled
! storm-control                Enabled
! arp-inspection               Enabled
! dhcp-rate-limit              Enabled
! Timer interval: 300 seconds

! When a port is err-disabled, watch it recover automatically:
SW-G# show interfaces fastethernet 0/1 status
! Status: err-disabled

! Wait 300 seconds (or trigger manually for lab):
SW-G(config)# interface fastethernet 0/1
SW-G(config-if)# shutdown
SW-G(config-if)# no shutdown
SW-G(config-if)# exit
SW-G# show interfaces fastethernet 0/1 status
! Status: connected   ← port is back
```

---

---

# WEAKNESS 8 — MANAGEMENT VLAN IN SAME SUBNET AS USERS (HIGH)

---

## What the diagram shows

The original IP plan puts Management SVIs (10.x.0.10, 10.x.0.11) in the same /24 subnet as user PCs (10.x.0.101–106) on VLAN 10. Even though VLAN 10 and VLAN 99 are different VLANs, they share the same IP subnet (10.x.0.0/24). A PC on VLAN 10 that learns the management SVI IP can send packets directly addressed to 10.1.0.10 — the switch's SSH port — via its default gateway (the router), because the router has routes to the whole /24.

**The fix:** Move management into a **dedicated smaller subnet** that is not reachable from user VLANs without an explicit ACL permit.

## Fix — Separate management addressing + ACL to protect SSH

```
! ════════════════════════════════════════════════════════
! REVISED IP PLAN — Management gets its own /28 subnet
! Old: Management SVI on 10.x.0.10/24 (shared with users)
! New: Management SVI on 192.168.x.1/28 (isolated)
! ════════════════════════════════════════════════════════

! Revised addressing:
! Green MGMT: 192.168.1.0/28  (192.168.1.1 – 192.168.1.14)
! Blue  MGMT: 192.168.2.0/28
! Red   MGMT: 192.168.3.0/28

! ── Reconfigure SVIs on all switches ─────────────────────

SW-G(config)# interface vlan 99
SW-G(config-if)# no ip address                        ! remove old address
SW-G(config-if)# ip address 192.168.1.10 255.255.255.240   ! new /28
SW-G(config-if)# no shutdown
SW-G(config-if)# exit
SW-G(config)# ip default-gateway 192.168.1.1          ! new gateway (R-GREEN MGMT SVI)

SW-B1(config)# interface vlan 99
SW-B1(config-if)# no ip address
SW-B1(config-if)# ip address 192.168.2.10 255.255.255.240
SW-B1(config-if)# no shutdown
SW-B1(config-if)# exit
SW-B1(config)# ip default-gateway 192.168.2.1

SW-B2(config)# interface vlan 99
SW-B2(config-if)# no ip address
SW-B2(config-if)# ip address 192.168.2.11 255.255.255.240
SW-B2(config-if)# no shutdown
SW-B2(config-if)# exit
SW-B2(config)# ip default-gateway 192.168.2.1

SW-R1(config)# interface vlan 99
SW-R1(config-if)# no ip address
SW-R1(config-if)# ip address 192.168.3.10 255.255.255.240
SW-R1(config-if)# no shutdown
SW-R1(config-if)# exit
SW-R1(config)# ip default-gateway 192.168.3.1

SW-R2(config)# interface vlan 99
SW-R2(config-if)# no ip address
SW-R2(config-if)# ip address 192.168.3.11 255.255.255.240
SW-R2(config-if)# no shutdown
SW-R2(config-if)# exit
SW-R2(config)# ip default-gateway 192.168.3.1


! ── Add MGMT SVIs on border routers ──────────────────────
! R-GREEN needs a VLAN 99 subinterface (or SVI) to be the gateway
! In this topology R-GREEN connects to SW-G via Gi0/0 (access port on VLAN 10).
! Add a MGMT VLAN subinterface on the trunk if SW-G uplink becomes a trunk,
! OR configure a loopback as the management gateway for simplicity:

R-GREEN(config)# interface loopback 99
R-GREEN(config-if)# ip address 192.168.1.1 255.255.255.240
R-GREEN(config-if)# exit

R-BLUE(config)# interface loopback 99
R-BLUE(config-if)# ip address 192.168.2.1 255.255.255.240
R-BLUE(config-if)# exit

R-RED(config)# interface loopback 99
R-RED(config-if)# ip address 192.168.3.1 255.255.255.240
R-RED(config-if)# exit


! ── ACL: Only permit SSH to management IPs from known admin subnets ───────────
! Deny all other hosts from reaching management IPs
! Apply inbound on the LAN interface of each router

R-GREEN(config)# ip access-list extended PROTECT_MGMT
R-GREEN(config-ext-nacl)# remark Allow SSH from admin PC only (adjust IP as needed)
R-GREEN(config-ext-nacl)# permit tcp host 10.1.0.101 192.168.1.0 0.0.0.15 eq 22
R-GREEN(config-ext-nacl)# remark Allow ICMP from admin for ping troubleshooting
R-GREEN(config-ext-nacl)# permit icmp host 10.1.0.101 192.168.1.0 0.0.0.15
R-GREEN(config-ext-nacl)# remark Block all other hosts from reaching management
R-GREEN(config-ext-nacl)# deny ip any 192.168.1.0 0.0.0.15
R-GREEN(config-ext-nacl)# remark Allow normal user traffic
R-GREEN(config-ext-nacl)# permit ip any any
R-GREEN(config-ext-nacl)# exit

R-GREEN(config)# interface gigabitethernet 0/0
R-GREEN(config-if)# ip access-group PROTECT_MGMT in
R-GREEN(config-if)# exit

! Apply equivalent ACLs (PROTECT_MGMT) on R-BLUE and R-RED Gi0/0
```

## W8 Verification

```
! From admin PC (10.1.0.101) — SSH to SW-G should work
PC-G1> ssh -l admin 192.168.1.10
! Succeeds — admin IP is explicitly permitted

! From a non-admin PC (10.1.0.102) — SSH to SW-G should be blocked
PC-G2> ssh -l admin 192.168.1.10
! Fails — ACL denies ip from 10.1.0.102 to 192.168.1.0/28

! Verify ACL hit counters
R-GREEN# show access-lists PROTECT_MGMT
! "deny ip any 192.168.1.0 0.0.0.15" — hit count increments for blocked attempts
```

---

---

# WEAKNESS 9 — WAN INTERFACES HAVE NO INBOUND ACL (HIGH)

---

## What the diagram shows

The three border routers connect to the WAN cloud with Gi0/1 interfaces. In the original config those interfaces have only an IP address — zero inbound filtering. Any traffic arriving from the WAN cloud hits the LAN-side of the router and the internal switches without any inspection.

## Fix — Inbound ACL on all WAN-facing router interfaces

```
! ════════════════════════════════════════════════════════
! WAN INBOUND ACL — apply to Gi0/1 on all three routers
! Only allow return traffic (established TCP), ICMP echo-reply,
! and legitimate peer-initiated traffic.
! Drop everything else inbound from the cloud.
! ════════════════════════════════════════════════════════

! ── R-GREEN Gi0/1 ────────────────────────────────────────
R-GREEN(config)# ip access-list extended WAN_INBOUND_GREEN
R-GREEN(config-ext-nacl)# remark Allow established return TCP sessions
R-GREEN(config-ext-nacl)# permit tcp any any established
R-GREEN(config-ext-nacl)# remark Allow ICMP echo-reply only (block unsolicited pings)
R-GREEN(config-ext-nacl)# permit icmp any any echo-reply
R-GREEN(config-ext-nacl)# permit icmp any any unreachable
R-GREEN(config-ext-nacl)# permit icmp any any time-exceeded
R-GREEN(config-ext-nacl)# remark Allow UDP return for DNS
R-GREEN(config-ext-nacl)# permit udp any any eq 53
R-GREEN(config-ext-nacl)# remark Allow NTP return
R-GREEN(config-ext-nacl)# permit udp any any eq 123
R-GREEN(config-ext-nacl)# remark Allow OSPF (if used for WAN routing later)
R-GREEN(config-ext-nacl)# permit ospf any any
R-GREEN(config-ext-nacl)# remark Allow SSH from Blue and Red LANs (inter-LAN management)
R-GREEN(config-ext-nacl)# permit tcp 10.2.0.0 0.0.0.255 192.168.1.0 0.0.0.15 eq 22
R-GREEN(config-ext-nacl)# permit tcp 10.3.0.0 0.0.0.255 192.168.1.0 0.0.0.15 eq 22
R-GREEN(config-ext-nacl)# remark Block everything else from the WAN
R-GREEN(config-ext-nacl)# deny ip any any log
R-GREEN(config-ext-nacl)# exit

R-GREEN(config)# interface gigabitethernet 0/1
R-GREEN(config-if)# ip access-group WAN_INBOUND_GREEN in
R-GREEN(config-if)# exit


! ── R-BLUE Gi0/1 ─────────────────────────────────────────
R-BLUE(config)# ip access-list extended WAN_INBOUND_BLUE
R-BLUE(config-ext-nacl)# permit tcp any any established
R-BLUE(config-ext-nacl)# permit icmp any any echo-reply
R-BLUE(config-ext-nacl)# permit icmp any any unreachable
R-BLUE(config-ext-nacl)# permit icmp any any time-exceeded
R-BLUE(config-ext-nacl)# permit udp any any eq 53
R-BLUE(config-ext-nacl)# permit udp any any eq 123
R-BLUE(config-ext-nacl)# permit ospf any any
R-BLUE(config-ext-nacl)# permit tcp 10.1.0.0 0.0.0.255 192.168.2.0 0.0.0.15 eq 22
R-BLUE(config-ext-nacl)# permit tcp 10.3.0.0 0.0.0.255 192.168.2.0 0.0.0.15 eq 22
R-BLUE(config-ext-nacl)# deny ip any any log
R-BLUE(config-ext-nacl)# exit

R-BLUE(config)# interface gigabitethernet 0/1
R-BLUE(config-if)# ip access-group WAN_INBOUND_BLUE in
R-BLUE(config-if)# exit


! ── R-RED Gi0/1 ──────────────────────────────────────────
R-RED(config)# ip access-list extended WAN_INBOUND_RED
R-RED(config-ext-nacl)# permit tcp any any established
R-RED(config-ext-nacl)# permit icmp any any echo-reply
R-RED(config-ext-nacl)# permit icmp any any unreachable
R-RED(config-ext-nacl)# permit icmp any any time-exceeded
R-RED(config-ext-nacl)# permit udp any any eq 53
R-RED(config-ext-nacl)# permit udp any any eq 123
R-RED(config-ext-nacl)# permit ospf any any
R-RED(config-ext-nacl)# permit tcp 10.1.0.0 0.0.0.255 192.168.3.0 0.0.0.15 eq 22
R-RED(config-ext-nacl)# permit tcp 10.2.0.0 0.0.0.255 192.168.3.0 0.0.0.15 eq 22
R-RED(config-ext-nacl)# deny ip any any log
R-RED(config-ext-nacl)# exit

R-RED(config)# interface gigabitethernet 0/1
R-RED(config-if)# ip access-group WAN_INBOUND_RED in
R-RED(config-if)# exit
```

## W9 Verification

```
! From inside Green LAN — ping Red LAN (initiated from inside, return traffic is established)
PC-G1> ping 10.3.0.101
! Works — reply packets match "permit tcp any any established" or "icmp echo-reply"

! From the cloud/outside — try to ping PC-G1 (unsolicited inbound)
! (simulate by doing a ping from R-BLUE WAN interface toward 10.1.0.101)
R-BLUE# ping 10.1.0.101 source gigabitethernet 0/1
! Fails — "deny ip any any" on R-GREEN's WAN inbound drops it

! Check ACL deny log
R-GREEN# show access-lists WAN_INBOUND_GREEN
! "deny ip any any log" — match count + syslog entries for dropped packets
```

---

---

# WEAKNESS 10 — NO ROUTING PROTOCOL AUTHENTICATION (MEDIUM)

---

## What the diagram shows

The three routers exchange routing information across the WAN cloud. The original config uses static routes — but if you ever switch to OSPF or the cloud has a router, protocol authentication is absent. Without it, a rogue device on the WAN can inject false routes and redirect all three LANs' traffic through itself.

## Fix — OSPF MD5 authentication on WAN links (replaces bare static routes for dynamic version)

```
! ════════════════════════════════════════════════════════
! OSPF WITH MD5 AUTHENTICATION — WAN links
! Replace static routes with OSPF for dynamic convergence
! AND authenticate all OSPF neighbour relationships.
! ════════════════════════════════════════════════════════

! ── R-GREEN ──────────────────────────────────────────────
R-GREEN(config)# router ospf 1
R-GREEN(config-router)# router-id 1.1.1.1
R-GREEN(config-router)# network 10.1.0.0 0.0.0.255 area 0     ! Green LAN
R-GREEN(config-router)# network 172.16.0.0 0.0.0.3 area 0     ! WAN link
R-GREEN(config-router)# passive-interface gigabitethernet 0/0  ! no OSPF on LAN side
R-GREEN(config-router)# exit

! MD5 authentication on the WAN interface
R-GREEN(config)# interface gigabitethernet 0/1
R-GREEN(config-if)# ip ospf authentication message-digest
R-GREEN(config-if)# ip ospf message-digest-key 1 md5 0SPF@Auth2024!
R-GREEN(config-if)# exit

! Remove the old static routes (now covered by OSPF)
R-GREEN(config)# no ip route 10.2.0.0 255.255.255.0 172.16.0.2
R-GREEN(config)# no ip route 10.3.0.0 255.255.255.0 172.16.0.2


! ── R-BLUE ───────────────────────────────────────────────
R-BLUE(config)# router ospf 1
R-BLUE(config-router)# router-id 2.2.2.2
R-BLUE(config-router)# network 10.2.0.0 0.0.0.255 area 0
R-BLUE(config-router)# network 172.16.0.8 0.0.0.3 area 0
R-BLUE(config-router)# passive-interface gigabitethernet 0/0
R-BLUE(config-router)# exit

R-BLUE(config)# interface gigabitethernet 0/1
R-BLUE(config-if)# ip ospf authentication message-digest
R-BLUE(config-if)# ip ospf message-digest-key 1 md5 0SPF@Auth2024!
R-BLUE(config-if)# exit

R-BLUE(config)# no ip route 10.1.0.0 255.255.255.0 172.16.0.10
R-BLUE(config)# no ip route 10.3.0.0 255.255.255.0 172.16.0.10


! ── R-RED ────────────────────────────────────────────────
R-RED(config)# router ospf 1
R-RED(config-router)# router-id 3.3.3.3
R-RED(config-router)# network 10.3.0.0 0.0.0.255 area 0
R-RED(config-router)# network 172.16.0.4 0.0.0.3 area 0
R-RED(config-router)# passive-interface gigabitethernet 0/0
R-RED(config-router)# exit

R-RED(config)# interface gigabitethernet 0/1
R-RED(config-if)# ip ospf authentication message-digest
R-RED(config-if)# ip ospf message-digest-key 1 md5 0SPF@Auth2024!
R-RED(config-if)# exit

R-RED(config)# no ip route 10.1.0.0 255.255.255.0 172.16.0.6
R-RED(config)# no ip route 10.2.0.0 255.255.255.0 172.16.0.6
```

## W10 Verification

```
! Check OSPF neighbours formed (requires a central WAN router or cloud device)
R-GREEN# show ip ospf neighbor
! Neighbor ID   Pri  State     Dead Time  Address       Interface
! 2.2.2.2       1    FULL/DR   00:00:38   172.16.0.X    Gi0/1
! 3.3.3.3       1    FULL/BDR  00:00:38   172.16.0.X    Gi0/1

! Verify routes are learned via OSPF
R-GREEN# show ip route ospf
! O  10.2.0.0/24 [110/2] via 172.16.0.X
! O  10.3.0.0/24 [110/2] via 172.16.0.X

! Verify authentication is working
R-GREEN# show ip ospf interface gigabitethernet 0/1
! Message digest authentication enabled
! Key-id 1  Algorithm MD5

! Try connecting an unauthenticated router to the WAN:
! It will never form OSPF adjacency (stays in EXSTART/EXCHANGE loop)
R-GREEN# debug ip ospf adj
! "Mismatched authentication type" or "MD5 authentication failed"
R-GREEN# undebug all
```

---

---

# WEAKNESS 11 — NO STATIC ROUTE TRACKING / FAILOVER (MEDIUM)

---

## What the diagram shows

If the lab keeps static routes instead of OSPF, a failed WAN link leaves stale static routes in the routing table pointing at an unreachable next-hop. The router keeps sending traffic into the black hole until an admin manually removes the route.

## Fix — IP SLA + Tracked static routes (floating static backup)

```
! ════════════════════════════════════════════════════════
! IP SLA + ROUTE TRACKING — R-GREEN
! Primary route is tracked. If the WAN next-hop stops responding,
! the primary route is removed and the floating backup takes over.
! ════════════════════════════════════════════════════════

! ── R-GREEN — track the WAN next-hop ─────────────────────
! IP SLA 1: probe WAN next-hop (172.16.0.2) every 5 seconds
R-GREEN(config)# ip sla 1
R-GREEN(config-ip-sla)# icmp-echo 172.16.0.2 source-interface gigabitethernet 0/1
R-GREEN(config-ip-sla-echo)# frequency 5         ! probe every 5 seconds
R-GREEN(config-ip-sla-echo)# exit
R-GREEN(config)# ip sla schedule 1 life forever start-time now

! Track object 1 — monitors IP SLA 1
R-GREEN(config)# track 1 ip sla 1 reachability

! Primary static routes use track 1 — removed if WAN drops
R-GREEN(config)# ip route 10.2.0.0 255.255.255.0 172.16.0.2 track 1
R-GREEN(config)# ip route 10.3.0.0 255.255.255.0 172.16.0.2 track 1

! Floating backup routes — higher admin distance (254), no tracking
! In a real network these would point to a backup WAN link.
! In a lab, they point to a null0 interface to prevent routing loops:
R-GREEN(config)# ip route 10.2.0.0 255.255.255.0 null0 254
R-GREEN(config)# ip route 10.3.0.0 255.255.255.0 null0 254

! Apply equivalent IP SLA + tracking on R-BLUE and R-RED
```

## W11 Verification

```
R-GREEN# show ip sla statistics 1
! Latest operation return code: OK
! Number of successes: N
! Probe success = WAN next-hop is alive

R-GREEN# show track 1
! Track 1: IP SLA 1 reachability
! Reachability is Up   ← route is in table
! Number of changes: 2

R-GREEN# show ip route
! S  10.2.0.0/24 [1/0] via 172.16.0.2    ← primary route active

! Simulate WAN failure — shut Gi0/1
R-GREEN(config)# interface gigabitethernet 0/1
R-GREEN(config-if)# shutdown
R-GREEN(config-if)# exit

R-GREEN# show track 1
! Reachability is Down  ← track object failed

R-GREEN# show ip route
! S  10.2.0.0/24 [254/0] via Null0       ← floating backup (null0 = drops traffic cleanly)
! Primary route was removed automatically — no black hole routing
```

---

---

# WEAKNESS 12 — NO LOGIN BRUTE-FORCE THROTTLE (HIGH)

---

## What the diagram shows

Every device in the topology accepts SSH. The original config limits retries to 3 per session (`ip ssh authentication-retries 3`) but nothing stops an attacker from opening thousands of sequential SSH sessions and trying a different password each time. There is no lockout period.

## Fix — `login block-for` on all devices + delay between attempts

```
! ════════════════════════════════════════════════════════
! LOGIN BLOCK-FOR — apply to ALL 8 devices
! After N failed attempts in M seconds, block ALL login
! attempts for K seconds (quiet period).
! ════════════════════════════════════════════════════════

! Apply to SW-G, SW-B1, SW-B2, SW-R1, SW-R2, R-GREEN, R-BLUE, R-RED

SW-G(config)# login block-for 120 attempts 5 within 30
! Translation:
!   If 5 failed login attempts occur within 30 seconds →
!   block ALL new logins for 120 seconds (quiet period)
!   During the quiet period: only the console still works

! Add a per-attempt delay to slow down sequential attempts
SW-G(config)# login delay 3                ! 3-second wait between each login attempt

! Permit console access during the quiet period (so you don't lock yourself out)
SW-G(config)# ip access-list standard CONSOLE_ONLY
SW-G(config-std-nacl)# permit 192.168.1.0 0.0.0.15     ! admin subnet always allowed
SW-G(config-std-nacl)# exit
SW-G(config)# login quiet-mode access-class CONSOLE_ONLY

! Repeat on all devices:
! SW-B1, SW-B2, SW-R1, SW-R2, R-GREEN, R-BLUE, R-RED
! Change the quiet-mode ACL to match each device's management subnet
```

## W12 Verification

```
SW-G# show login
! Total failed logins: 0
! Blocking period: not active

! Trigger the block — attempt 5 wrong passwords within 30 seconds
! (Try SSH with wrong password 5 times rapidly)
SW-G# show login
! Blocking period: Active
! Remaining blocking time: 95 seconds

! All SSH attempts during quiet period are silently dropped
! Console still works — login via console cable if needed

SW-G# show login failures
! Login failure details:
! Username   Src-Addr        Failure time
! admin      10.1.0.102      12:34:56 UTC Dec 29 2026
! (IP address of the attacker logged — feeds into syslog / SNMP)
```

---

---

# WEAKNESS 13 — NO AAA — AUTHENTICATION IS UNLOGGED (HIGH)

---

## What the diagram shows

Every device uses `login local` on the VTY lines — authentication works but produces minimal audit trail. Without AAA (Authentication, Authorization, Accounting), there is no record of who logged in, when, what commands they ran, or whether they escalated to privilege 15. In a multi-user lab with admin, noc, and viewer accounts, this means no accountability.

## Fix — AAA with local fallback and command accounting

```
! ════════════════════════════════════════════════════════
! AAA — apply to ALL 8 devices
! Using local database (no RADIUS/TACACS server in this lab).
! Provides: authentication logging, authorisation per user,
! and command accounting to syslog.
! ════════════════════════════════════════════════════════

! Apply to SW-G, SW-B1, SW-B2, SW-R1, SW-R2, R-GREEN, R-BLUE, R-RED

SW-G(config)# aaa new-model                               ! enable AAA framework

! Authentication: use local database, fall back to enable password if DB fails
SW-G(config)# aaa authentication login DEFAULT local enable
SW-G(config)# aaa authentication login CONSOLE_AUTH local   ! separate console policy

! Authorisation: enforce privilege levels from local user database
SW-G(config)# aaa authorization exec DEFAULT local if-authenticated

! Accounting: log start/stop of exec sessions + all commands to syslog
SW-G(config)# aaa accounting exec DEFAULT start-stop local
SW-G(config)# aaa accounting commands 1 DEFAULT start-stop local   ! priv-1 commands
SW-G(config)# aaa accounting commands 15 DEFAULT start-stop local  ! priv-15 commands

! Apply the AAA login list to VTY lines
SW-G(config)# line vty 0 15
SW-G(config-line)# login authentication DEFAULT       ! use AAA, not bare login local
SW-G(config-line)# authorization exec DEFAULT
SW-G(config-line)# accounting exec DEFAULT
SW-G(config-line)# exit

! Apply the console policy to the console line
SW-G(config)# line console 0
SW-G(config-line)# login authentication CONSOLE_AUTH
SW-G(config-line)# exit
```

## W13 Verification

```
! Check AAA is active
SW-G# show aaa sessions
! Displays all active AAA-authenticated sessions with username + source IP

! Log in as "noc" user (privilege 7)
! Try a privilege-15 command:
SW-G(noc)> show running-config
! % Authorization failed.    ← AAA rejected the command for privilege 7

! Check accounting log (syslog server at 10.1.0.50 receives these):
! %AAA-6-ACCT_LOW_MEM_FAIL or look at logging buffer:
SW-G# show logging
! *Dec 29 12:35:00: %SYS-6-USERLOG_INFO: Message from tty2(admin): logged in
! *Dec 29 12:36:10: %SYS-6-USERLOG_INFO: admin executed: show running-config

! Verify accounting records exist
SW-G# show aaa accounting
! Shows accounting method list and whether records are being generated
```

---

---

# WEAKNESS 14 — SNMP v2c (CLEARTEXT COMMUNITY STRING) (HIGH)

---

## What the diagram shows

The original config uses `snmp-server community N3tw0rkM0n RO` — SNMPv2c. The community string travels in cleartext inside every SNMP UDP packet. Any attacker with a packet capture on the management VLAN (once inside) can read the community string and query or modify (with the RW string) every device in the topology. The RW community gives full write access to device configuration via SNMP.

## Fix — Upgrade to SNMPv3 with authentication and privacy (AES encryption)

```
! ════════════════════════════════════════════════════════
! SNMP v3 with authPriv (authenticated + encrypted)
! Apply to ALL 8 devices.
! SNMPv3 replaces communities with user accounts that have
! auth password (SHA) and priv password (AES-128).
! ════════════════════════════════════════════════════════

! Step 1: Remove old v2c communities (they are cleartext — delete them)
SW-G(config)# no snmp-server community N3tw0rkM0n RO
SW-G(config)# no snmp-server community N3tw0rkWr RW

! Step 2: Create SNMPv3 group — authPriv level (auth + encryption required)
SW-G(config)# snmp-server group SNMPV3_RO v3 priv           ! read-only group
SW-G(config)# snmp-server group SNMPV3_RW v3 priv write v1default ! read-write group

! Step 3: Create SNMPv3 users (auth = SHA, priv = AES128)
SW-G(config)# snmp-server user snmp_monitor SNMPV3_RO v3 auth sha SNMPauth@2024 priv aes 128 SNMPpriv@2024
SW-G(config)# snmp-server user snmp_admin  SNMPV3_RW v3 auth sha SNMPauth@2024 priv aes 128 SNMPpriv@2024

! Step 4: Restrict SNMP access to only the management subnet (ACL)
SW-G(config)# ip access-list standard SNMP_ALLOWED
SW-G(config-std-nacl)# permit 192.168.1.0 0.0.0.15     ! only management subnet
SW-G(config-std-nacl)# exit
SW-G(config)# snmp-server group SNMPV3_RO v3 priv access SNMP_ALLOWED

! Step 5: Configure SNMP traps (v3 encrypted)
SW-G(config)# snmp-server host 10.1.0.50 version 3 priv snmp_monitor
SW-G(config)# snmp-server enable traps
SW-G(config)# snmp-server enable traps stp
SW-G(config)# snmp-server enable traps port-security
SW-G(config)# snmp-server enable traps snmp linkdown linkup

! Repeat the full block on:
! SW-B1, SW-B2, SW-R1, SW-R2, R-GREEN, R-BLUE, R-RED
! Adjust SNMP_ALLOWED subnet to match each device's management subnet
```

## W14 Verification

```
! Confirm v2c communities are gone
SW-G# show snmp community
! No output — communities deleted

! Confirm v3 users exist
SW-G# show snmp user
! User name: snmp_monitor
! Engine ID: 80000009030000ABCDEF (device-specific)
! Authentication Protocol: SHA
! Privacy Protocol: AES128
! Group name: SNMPV3_RO

! From your SNMP manager — query using v3 credentials:
! snmpwalk -v3 -l authPriv -u snmp_monitor -a SHA -A "SNMPauth@2024" \
!          -x AES -X "SNMPpriv@2024" 192.168.1.10 sysDescr
! Returns the device description — confirming encrypted v3 works

! Try querying with v2c (old community) — must fail:
! snmpwalk -v2c -c N3tw0rkM0n 192.168.1.10 sysDescr
! No response — community is gone, v2c rejected
```

---

---

# WEAKNESS REMEDIATION — UPDATED SECURITY SUMMARY TABLE

---

```
╔═══════╦═══════╦══════════════════════════════════╦════════════════════════════════════════════════╗
║  #    ║ Layer ║ Weakness                         ║ Protection Applied                             ║
╠═══════╬═══════╬══════════════════════════════════╬════════════════════════════════════════════════╣
║  W1   ║  L2   ║ No DHCP Snooping                 ║ ip dhcp snooping vlan 10,99 on all switches    ║
║  W2   ║  L2   ║ No Dynamic ARP Inspection        ║ ip arp inspection vlan 10,99 on all switches   ║
║  W3   ║  L2   ║ No IP Source Guard               ║ ip verify source on all PC ports               ║
║  W4   ║  L2   ║ VTP default server mode          ║ vtp mode transparent on all switches           ║
║  W5   ║  L2   ║ CDP on all ports                 ║ no cdp enable on all PC/WAN-facing ports       ║
║  W6   ║  L2   ║ No Storm Control                 ║ storm-control broadcast/multicast level 20%    ║
║  W7   ║  L2   ║ No errdisable auto-recovery      ║ errdisable recovery cause (5 causes, 300s)     ║
║  W8   ║  L3   ║ MGMT VLAN in user subnet         ║ Dedicated 192.168.x.0/28 + PROTECT_MGMT ACL   ║
║  W9   ║  L3   ║ No WAN inbound ACL               ║ WAN_INBOUND_x ACL on all Gi0/1 interfaces      ║
║  W10  ║  L3   ║ No routing protocol auth         ║ OSPF MD5 authentication on all WAN interfaces  ║
║  W11  ║  L3   ║ No route tracking / failover     ║ IP SLA + tracked static routes + floating null0║
║  W12  ║  L4   ║ No login brute-force throttle    ║ login block-for 120 attempts 5 within 30       ║
║  W13  ║  L5   ║ No AAA — login unlogged          ║ aaa new-model + accounting exec + commands     ║
║  W14  ║  L7   ║ SNMP v2c cleartext community     ║ SNMPv3 authPriv (SHA auth + AES-128 priv)      ║
╚═══════╩═══════╩══════════════════════════════════╩════════════════════════════════════════════════╝
```

---

---

# WEAKNESS VERIFICATION — COMPLETE CHECKLIST

---

```
! ── W1: DHCP Snooping ────────────────────────────────────────────────────────
[ ] SW-G# show ip dhcp snooping              → "DHCP snooping is enabled, VLANs: 10,99"
[ ] SW-G# show ip dhcp snooping binding      → PC MAC→IP entries appear after DHCP
[ ] Rogue DHCP server on Fa0/x               → offer dropped, stats counter increments

! ── W2: Dynamic ARP Inspection ───────────────────────────────────────────────
[ ] SW-G# show ip arp inspection             → Vlan 10 Enabled Active
[ ] Gi0/1 (uplink) show trust state          → Trusted
[ ] Fa0/1–3 show trust state                 → Untrusted, Rate 100 pps
[ ] Gratuitous ARP spoof from PC             → dropped, violation counter increments

! ── W3: IP Source Guard ──────────────────────────────────────────────────────
[ ] SW-G# show ip verify source              → Fa0/1 filter-mode active, correct IP bound
[ ] PC changes IP to unregistered address    → traffic dropped silently
[ ] PC gets IP via DHCP                      → traffic flows normally

! ── W4: VTP ──────────────────────────────────────────────────────────────────
[ ] All switches: show vtp status            → "VTP Operating Mode: Transparent"
[ ] Rogue switch with rev 999 connected      → VLAN database unchanged on all switches

! ── W5: CDP ──────────────────────────────────────────────────────────────────
[ ] SW-G# show cdp interface fa0/1           → "CDP is not enabled"
[ ] R-GREEN# show cdp interface gi0/1        → "CDP is not enabled" (WAN port)
[ ] SW-G# show cdp neighbors                 → R-GREEN still visible via Gi0/1

! ── W6: Storm Control ────────────────────────────────────────────────────────
[ ] SW-G# show storm-control fa0/1           → Forwarding, 20.00%/20.00% thresholds set
[ ] Generate broadcast flood                 → port goes err-disabled, SNMP trap sent

! ── W7: Errdisable Recovery ──────────────────────────────────────────────────
[ ] SW-G# show errdisable recovery           → bpduguard, storm-control enabled, 300s
[ ] Trigger BPDU Guard shutdown              → port recovers automatically after 5 min

! ── W8: Management Subnet Isolation ─────────────────────────────────────────
[ ] SW-G VLAN 99 SVI                         → 192.168.1.10/28 (not 10.1.0.10/24)
[ ] PC-G2 (non-admin) ping 192.168.1.10      → denied by PROTECT_MGMT ACL
[ ] PC-G1 (admin) ssh to 192.168.1.10        → succeeds

! ── W9: WAN Inbound ACL ──────────────────────────────────────────────────────
[ ] R-GREEN# show access-lists WAN_INBOUND_GREEN → rule list visible
[ ] Ping from WAN-side to 10.1.0.101          → denied, deny counter increments
[ ] Established TCP from Green LAN outbound   → reply traffic passes (established)

! ── W10: OSPF Authentication ─────────────────────────────────────────────────
[ ] R-GREEN# show ip ospf neighbor            → FULL state neighbors present
[ ] R-GREEN# show ip ospf interface gi0/1     → "Message digest authentication enabled"
[ ] Unauthenticated OSPF peer connects        → never reaches FULL state

! ── W11: IP SLA Tracking ─────────────────────────────────────────────────────
[ ] R-GREEN# show ip sla statistics 1         → "Return code: OK"
[ ] R-GREEN# show track 1                     → "Reachability is Up"
[ ] Shut Gi0/1 on R-GREEN                     → tracked route removed, floating backup installs

! ── W12: Login Block ─────────────────────────────────────────────────────────
[ ] 5 failed SSH attempts in 30 seconds       → "login block-for" activates
[ ] SW-G# show login                          → "Blocking period: Active, Xs remaining"
[ ] Console still works during quiet period   → console login succeeds

! ── W13: AAA ─────────────────────────────────────────────────────────────────
[ ] SW-G# show aaa sessions                   → active sessions with usernames
[ ] "noc" user tries show running-config      → "% Authorization failed"
[ ] SW-G# show logging                        → login/logout events timestamped

! ── W14: SNMPv3 ──────────────────────────────────────────────────────────────
[ ] SW-G# show snmp community                 → empty (v2c communities deleted)
[ ] SW-G# show snmp user                      → snmp_monitor, SHA, AES128 listed
[ ] SNMPv3 walk from monitoring tool          → returns data (auth+priv working)
[ ] SNMPv2c query with old community          → no response (rejected)
```

---

> **What changed from the original file:**
> The 14 weaknesses above were all absent from the original configuration.
> Every fix is additive — it layers on top of the existing L1–L7 config without removing anything.
> Apply the fixes in order W1 → W14 because W2 (DAI) depends on W1 (DHCP Snooping),
> and W3 (IPSG) depends on W1 (DHCP Snooping binding table).
