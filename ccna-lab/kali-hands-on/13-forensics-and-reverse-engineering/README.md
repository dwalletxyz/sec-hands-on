# 13 — Forensics and Reverse Engineering

Digital forensics investigates compromised systems to reconstruct what happened — when, how, and who. Reverse engineering analyzes binaries to understand malware behavior without source code.

---

## OSI Layer Context

| Layer | Relevance |
|-------|-----------|
| **L7 Application** | Malware behavior: C2 protocols, payload execution, registry changes |
| **L6 Presentation** | Encoded/encrypted payloads, obfuscated scripts |
| **L5 Session** | C2 session analysis (beaconing intervals, encrypted channels) |
| **L4 Transport** | Network IOCs: ports, protocols used by malware |
| **L3 Network** | C2 IP addresses, network traffic in PCAP |
| **L2 Data Link** | MAC addresses in traffic captures |
| **L1 Physical** | Disk images, memory dumps, USB forensics |

---

## Logical Order

```
1. Acquisition: image the disk / dump memory (maintain chain of custody)
2. Verification: hash the image (MD5/SHA256) — do not work on originals
3. Memory forensics: running processes, network connections, injected code
4. Disk forensics: file system timeline, deleted files, artifacts
5. Log analysis: syslog, Windows event logs, web server logs
6. Malware analysis (static): strings, file type, imports
7. Malware analysis (dynamic): run in sandbox, observe behavior
8. Reverse engineering: disassemble/decompile binary
9. Report: timeline, IOCs, root cause, impact
```

---

## Tools

### Autopsy — GUI Digital Forensics Platform

```bash
# Launch
sudo autopsy

# Access via browser: http://localhost:9999/autopsy

# Workflow:
# 1. New Case → Case name, investigator name
# 2. Add Host → Add Image (disk image file: .dd, .E01, .img)
# 3. Add Filesystem → Browse image partitions
# 4. Analyze:
#    - File Analysis → browse files, recover deleted
#    - Keyword Search → search for strings in image
#    - File Type Sorting → group by extension
#    - Timeline → chronological activity
#    - Hash Database → flag known-bad files

# Create a disk image to analyze:
sudo dd if=/dev/sda of=/tmp/disk_image.dd bs=4M status=progress
# Hash it immediately:
md5sum /tmp/disk_image.dd > /tmp/disk_image.md5
sha256sum /tmp/disk_image.dd > /tmp/disk_image.sha256
```

**OSI Layer:** L1 (disk), L7 (file artifacts)  
**Weakness exposed (evidence of):** Malware persistence, unauthorized access, data exfiltration  
**Defense side:** Logging, immutable audit trails, FIM

---

### Volatility 3 — Memory Forensics

```bash
# Volatility 3 (Kali comes with vol.py)
vol -h    # help
vol --info | grep linux   # list Linux plugins

# --- Acquire memory dump ---
# LiME (Linux Memory Extractor) — kernel module
# insmod lime.ko path=/tmp/mem.lime format=lime
# Or vmem files from VMware, VirtualBox, etc.

# --- Analyze Windows memory dump ---
# List processes
vol -f /tmp/memory.vmem windows.pslist

# Process tree
vol -f /tmp/memory.vmem windows.pstree

# Detect hidden/injected processes
vol -f /tmp/memory.vmem windows.psscan        # scan physical memory
vol -f /tmp/memory.vmem windows.cmdline       # command line args
vol -f /tmp/memory.vmem windows.dlllist --pid 1234

# Network connections
vol -f /tmp/memory.vmem windows.netstat

# Dump a process
vol -f /tmp/memory.vmem windows.dumpfiles --pid 1234

# Registry analysis
vol -f /tmp/memory.vmem windows.registry.printkey

# Injected code detection
vol -f /tmp/memory.vmem windows.malfind

# --- Analyze Linux memory dump ---
vol -f /tmp/mem.lime linux.pslist
vol -f /tmp/mem.lime linux.bash
vol -f /tmp/mem.lime linux.netstat
vol -f /tmp/mem.lime linux.malfind

# Extract strings from memory dump
strings /tmp/memory.vmem | grep -i "password\|http\|cmd"
```

**OSI Layer:** L7 (process artifacts), L4–L7 (network artifacts in memory)  
**Weakness exposed (evidence of):** Code injection, hidden processes, C2 connections, stolen credentials  
**Defense side:** Memory protection (KASLR, DEP, CFG); EDR with memory scanning

---

### Binwalk — Firmware Analysis

```bash
# Scan firmware for embedded files
binwalk firmware.bin

# Extract all embedded files
binwalk -e firmware.bin
binwalk --dd='.*' firmware.bin   # extract everything

# Analyze a specific file within extracted content
cd _firmware.bin.extracted/
file squashfs-root   # identify filesystem type

# Entropy analysis (high entropy = encrypted/compressed)
binwalk -E firmware.bin

# Extract filesystem
unsquashfs squashfs-root   # for SquashFS firmware
```

**OSI Layer:** L7 (embedded code/config analysis)  
**Weakness exposed:** Hardcoded credentials, debug interfaces, vulnerable packages in firmware  
**Defense:** Remove debug interfaces; encrypt firmware; sign firmware updates

---

### Foremost / Scalpel — File Carving

```bash
# Recover deleted files from disk image by file header signatures
sudo foremost -t all -i /tmp/disk_image.dd -o /tmp/recovered/

# Recover specific types
sudo foremost -t jpg,pdf,doc,zip -i /tmp/disk_image.dd -o /tmp/recovered/

# Scalpel (more configurable)
sudo scalpel /tmp/disk_image.dd -o /tmp/scalpel_out/
```

**OSI Layer:** L1 (raw disk blocks)  
**Weakness exposed (evidence of):** Deleted but recoverable files, evidence destruction attempts  
**Defense side:** Secure wipe (shred, DBAN); full-disk encryption

---

### Ghidra — Reverse Engineering / Disassembler

```bash
# Launch
ghidraRun

# Workflow:
# 1. New Project → Non-Shared Project → give name
# 2. Import File → drag in suspicious binary (.exe, .elf, .dll)
# 3. Analyze: Accept defaults → Analyze
# 4. Navigate:
#    - Symbol Tree: functions, strings, imports, exports
#    - Decompiler: auto-decompiles machine code to pseudo-C
#    - Listing: assembly view
# 5. String search: Search → For Strings → look for URLs, IPs, C2 domains
# 6. Import table: check imported DLLs/functions → understand capabilities
#    (CreateRemoteThread → process injection; InternetOpenUrl → C2)
# 7. Rename functions as you understand them
# 8. Cross-references: right-click → References → Find all refs to function
```

**OSI Layer:** L7 (binary analysis)  
**Weakness exposed (discovered in malware):** C2 URLs, encryption keys, anti-AV techniques, capabilities  
**Defense:** Code signing; application whitelisting; sandbox execution analysis

---

### radare2 / r2 — Advanced Binary Analysis

```bash
# Open binary
r2 /tmp/suspicious.elf

# Analyze
> aaaa       # analyze all (functions, strings, etc.)
> afl        # list all functions
> pdf @main  # print disassembly of main
> iz         # list strings
> ii         # imports
> iS         # sections
> s main     # seek to main
> VV         # visual mode (graph)
> q          # quit

# Search for specific string
> / http
> / /bin/sh

# Hexdump
> px 64 @0x0804abcd
```

**OSI Layer:** L7 (binary)  
**Weakness exposed:** Same as Ghidra — deeper for experienced analysts  
**Defense:** Same as above

---

### Strings + file + objdump — Quick Static Analysis

```bash
# Identify file type
file suspicious.bin

# Extract printable strings (minimum length 8)
strings -n 8 suspicious.bin | less

# Find interesting strings
strings suspicious.bin | grep -iE "http|\.onion|password|CreateRemoteThread|WScript|powershell|cmd.exe|/bin/sh"

# Examine headers (ELF)
readelf -h suspicious.elf
readelf -S suspicious.elf    # sections
readelf -d suspicious.elf    # dynamic deps

# Disassemble (ELF/PE)
objdump -d suspicious.elf | less

# PE headers (Windows)
sudo apt install python3-pefile -y
python3 -c "
import pefile
pe = pefile.PE('suspicious.exe')
for entry in pe.DIRECTORY_ENTRY_IMPORT:
    print(entry.dll.decode())
    for imp in entry.imports:
        print('  ', imp.name)
"
```

---

### Cuckoo Sandbox — Automated Dynamic Malware Analysis

```bash
# Install Cuckoo (complex — Docker version easier)
sudo apt install cuckoo -y
# Or use docker:
docker pull blacktop/cuckoo
docker run -d --name cuckoo blacktop/cuckoo

# Submit sample
cuckoo submit /tmp/suspicious.exe
# Runs in isolated Windows VM, records:
# - API calls, registry changes, file system changes
# - Network traffic (PCAP)
# - Screenshots
# - Process tree
# - Dropped files

# Access web interface: http://localhost:8080

# View report
cuckoo report 1   # task ID 1
```

**OSI Layer:** L7 (behavior), L3–L7 (network IOCs)  
**Weakness exposed (discovered):** Malware capabilities, C2 infrastructure, persistence mechanisms  
**Defense:** Network segmentation; EDR; application whitelisting

---

## Hands-On Lab Scenario

**Analyze a known-safe malware sample (EICAR) or a CTF binary**

```bash
# Step 1 — Acquire and hash a suspicious file
sha256sum /tmp/suspicious.exe
md5sum /tmp/suspicious.exe
# Check hash on VirusTotal: https://www.virustotal.com

# Step 2 — Quick static analysis
file /tmp/suspicious.exe
strings -n 8 /tmp/suspicious.exe | grep -iE "http|\.exe|cmd|powershell"
objdump -d /tmp/suspicious.exe | head -100

# Step 3 — Ghidra deep analysis
ghidraRun
# Import → analyze → check imports table → decompile main

# Step 4 — Memory forensics (simulated)
# Download a practice memory image from: https://github.com/volatilityfoundation/volatility/wiki/Memory-Samples
vol -f memory.vmem windows.pslist
vol -f memory.vmem windows.netstat
vol -f memory.vmem windows.malfind

# Step 5 — Document IOCs:
# File hash, C2 IPs, mutexes, registry keys, file drops, network signatures
```

---

## Security Weaknesses Summary

| Weakness | Impact | Mitigation |
|----------|--------|-----------|
| No memory forensics capability | Code injection undetected | EDR with memory scanning; Volatility training |
| No log retention / SIEM | Forensic investigation impossible | Centralized syslog; 90-day minimum retention |
| Cleartext credentials in memory | Credential theft via memory dump | Credential Guard; LSASS protection |
| Hardcoded creds in firmware/binaries | Easy extraction via strings/Ghidra | Secrets management; never hardcode credentials |
| No sandbox for email attachments | Malware runs directly on user PC | Email sandbox (CrowdStrike, Proofpoint) |
| No chain-of-custody procedures | Evidence inadmissible; re-analysis unreliable | Write-block before imaging; hash immediately |
| Deleted files recoverable | Privacy breach; evidence of exfil discovered | Full-disk encryption; secure wipe procedures |
