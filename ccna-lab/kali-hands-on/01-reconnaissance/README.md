# 01 — Reconnaissance

Reconnaissance is the first phase of any penetration test or attack. The goal is to gather as much information about a target as possible **before** touching it. No packets are sent to the target during passive recon; active recon makes direct contact.

---

## OSI Layer Context

| Layer | Relevance |
|-------|-----------|
| **L7 Application** | WHOIS, DNS, HTTP headers, web scraping |
| **L6 Presentation** | SSL/TLS certificate details, encoding |
| **L5 Session** | Service banners, session tokens |
| **L4 Transport** | Open port hints from public sources |
| **L3 Network** | IP geolocation, ASN, BGP route leaks |
| **L2 Data Link** | MAC OUI lookups (passive, public data) |
| **L1 Physical** | Physical address from WHOIS records |

---

## Logical Order

```
1. Define target scope (IPs, domains, org name)
2. Passive OSINT — no direct contact
   a. WHOIS / RDAP
   b. DNS enumeration (public resolvers)
   c. Certificate transparency logs
   d. Google/Shodan/Censys dorks
   e. Social media & employee profiling
3. Active recon — direct contact
   a. DNS zone transfer attempts
   b. Web crawling / spidering
   c. Email harvesting
4. Document and correlate all findings
```

---

## Tools

### theHarvester
Aggregates emails, subdomains, hosts, employee names from public sources.

```bash
# Install / verify
theHarvester --version

# Harvest emails and subdomains from Google (passive)
theHarvester -d example.com -b google -l 500

# Use multiple sources
theHarvester -d example.com -b google,bing,linkedin,shodan -l 200

# Save to HTML report
theHarvester -d example.com -b all -l 300 -f /tmp/harvest_report
```

**OSI Layer:** L7 (DNS/HTTP queries to search engines)  
**Weakness exposed:** Public email addresses → phishing targets; subdomains → attack surface  
**Defense:** Minimize public email exposure; use catch-all domains; monitor CT logs

---

### Maltego (Community Edition)
Visual OSINT and link-analysis tool. Maps relationships between domains, IPs, emails, people.

```bash
# Launch GUI
maltego

# Workflow inside GUI:
# 1. New graph → drag "Domain" entity → enter target.com
# 2. Run transform: "To DNS Name" → reveals subdomains
# 3. Run transform: "To IP Address" → maps IPs
# 4. Run transform: "To Email Address [PGP]" → harvests emails
# 5. Export graph as PDF/image for report
```

**OSI Layer:** L7  
**Weakness exposed:** Organizational structure, infrastructure relationships  
**Defense:** Limit WHOIS contact data; use privacy protection on domain registrations

---

### Recon-ng
Modular web reconnaissance framework (similar to Metasploit but for OSINT).

```bash
recon-ng

# Inside recon-ng console:
workspaces create target_corp
db insert domains -- then enter domain manually

# Load and run modules
modules load recon/domains-hosts/hackertarget
run

modules load recon/domains-contacts/whois_pocs
run

modules load recon/hosts-hosts/resolve
run

# View all collected data
show hosts
show contacts

# Generate report
modules load reporting/html
options set FILENAME /tmp/recon_report.html
run
```

**OSI Layer:** L7, L3  
**Weakness exposed:** Hosts, contacts, cloud assets  
**Defense:** Suppress reverse-DNS PTR records; use registrar privacy

---

### WHOIS / RDAP

```bash
# Standard WHOIS
whois example.com
whois 203.0.113.10

# RDAP (modern structured format)
curl https://rdap.org/domain/example.com | python3 -m json.tool

# Check registrar, registrant, name servers, creation/expiry dates
# Look for: admin contact email, phone, address
```

**OSI Layer:** L7, L3  
**Weakness exposed:** Registrant identity, DNS servers, expiry date (domain hijack risk)  
**Defense:** Enable WHOIS privacy; renew domains early; lock domain at registrar

---

### DNSRecon
Advanced DNS enumeration: zone transfers, brute-force, reverse lookup.

```bash
# Standard enumeration
dnsrecon -d example.com

# Attempt zone transfer
dnsrecon -d example.com -t axfr

# Brute-force subdomains with wordlist
dnsrecon -d example.com -t brt -D /usr/share/wordlists/dnsmap.txt

# Reverse lookup on CIDR range
dnsrecon -r 203.0.113.0/24

# Google enumeration
dnsrecon -d example.com -t goo
```

**OSI Layer:** L7, L3  
**Weakness exposed:** Zone transfer leaks ALL DNS records; reveals internal hosts  
**Defense:** Restrict AXFR to authorized secondary DNS servers only (`allow-transfer`)

---

### Shodan CLI
Search engine for internet-connected devices. Queries Shodan's indexed data (passive — no direct scan).

```bash
# Configure API key
shodan init YOUR_API_KEY

# Search for target IP
shodan host 203.0.113.10

# Search by domain/org
shodan search org:"Example Corp" --fields ip_str,port,product,version

# Search for vulnerable services
shodan search "apache 2.2" --fields ip_str,port

# Count results
shodan count "default password"

# Download results to file
shodan download results apache_old
shodan parse --fields ip_str,port,product results.json.gz
```

**OSI Layer:** L3, L4, L7  
**Weakness exposed:** Exposed services, default credentials, unpatched versions  
**Defense:** Firewall internet-facing services; remove banners; keep software patched

---

### Censys / Amass

```bash
# Amass — comprehensive subdomain enumeration
amass enum -d example.com

# Passive only (no direct DNS queries to target)
amass enum -passive -d example.com

# Active with brute-force
amass enum -active -brute -d example.com -w /usr/share/wordlists/amass/subdomains.lst

# Intel mode — find related domains/ASNs
amass intel -org "Example Corp"
amass intel -asn 15169
```

**OSI Layer:** L7, L3  
**Weakness exposed:** Shadow IT subdomains, forgotten/unpatched services  
**Defense:** Maintain an asset inventory; decommission unused subdomains promptly

---

### Spiderfoot

```bash
# Web UI mode (default)
spiderfoot -l 127.0.0.1:5001
# Open browser to http://127.0.0.1:5001
# New scan → enter domain → select modules → Start

# CLI mode
spiderfoot -s example.com -t INTERNET_NAME -m sfp_dns,sfp_whois -o table
```

**OSI Layer:** L7  
**Weakness exposed:** Full OSINT map of a target's digital footprint  
**Defense:** Monitor your own exposure with SpiderFoot periodically

---

## Hands-On Lab Scenario

**Scenario:** You are hired to test `testphp.vulnweb.com` (a legal practice target by Acunetix).

```bash
# Step 1 — WHOIS
whois vulnweb.com

# Step 2 — DNS recon
dnsrecon -d vulnweb.com -t std
dnsrecon -d vulnweb.com -t axfr

# Step 3 — Subdomain discovery
amass enum -passive -d vulnweb.com

# Step 4 — Email harvesting
theHarvester -d vulnweb.com -b google,bing -l 100

# Step 5 — Shodan lookup
shodan host $(dig +short vulnweb.com | head -1)

# Step 6 — Document: IP addresses, subdomains, emails, technologies found
```

---

## Security Weaknesses Summary

| Weakness | Impact | Mitigation |
|----------|--------|-----------|
| Open WHOIS contact data | Phishing, social engineering | Enable registrar privacy |
| DNS zone transfer enabled | Full DNS record leak | Restrict AXFR by IP |
| Unmonitored subdomains | Forgotten vulnerable services | Continuous asset discovery |
| Public service banners | Version fingerprinting | Suppress/fake banners |
| Email addresses indexed publicly | Credential stuffing, spear phishing | Monitor with HaveIBeenPwned |
