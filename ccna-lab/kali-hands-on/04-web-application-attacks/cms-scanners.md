# Option A — CMS Scanners (Web Application Attacks)

Content Management Systems (WordPress, Joomla, Drupal) run a large portion of the internet and have specific attack tools in Kali.

---

## OSI Layer Context

All CMS attacks operate at **Layer 7 (Application)** — HTTP/HTTPS requests probing CMS-specific paths, plugins, themes, and user enumeration endpoints.

---

## Logical Order

```
1. Fingerprint the CMS type and version
2. Enumerate installed plugins/themes/users
3. Cross-reference versions with CVE databases
4. Brute-force login if no other entry point
5. Exploit vulnerable plugin/theme
6. Document findings
```

---

## Tools

### WPScan — WordPress Security Scanner

```bash
# Basic scan (no API token — limited CVE output)
wpscan --url http://target.com

# Enumerate users
wpscan --url http://target.com -e u

# Enumerate plugins (passive)
wpscan --url http://target.com -e p

# Enumerate all plugins (aggressive — sends more requests)
wpscan --url http://target.com -e ap

# Enumerate all themes
wpscan --url http://target.com -e at

# Enumerate timthumbs (vulnerable image resizing script)
wpscan --url http://target.com -e tt

# Full enumeration (users + plugins + themes + timthumbs)
wpscan --url http://target.com -e u,ap,at,tt

# With WPScan API token (get free token at wpscan.com)
wpscan --url http://target.com --api-token YOUR_TOKEN -e ap,u

# Brute-force WordPress login
wpscan --url http://target.com --usernames admin --passwords /usr/share/wordlists/rockyou.txt

# Brute-force with enumerated users
wpscan --url http://target.com -e u --passwords /usr/share/wordlists/rockyou.txt

# HTTPS target
wpscan --url https://target.com --disable-tls-checks

# Proxy through Burp
wpscan --url http://target.com --proxy http://127.0.0.1:8080

# Output to file
wpscan --url http://target.com -o /tmp/wp_scan.txt --format txt
wpscan --url http://target.com -o /tmp/wp_scan.json --format json

# Stealthy mode (random user agent, delay)
wpscan --url http://target.com --random-user-agent --throttle 500
```

**Weakness exposed:**
- Outdated WordPress core versions with known CVEs
- Vulnerable plugins (most WP compromises are via plugins)
- User enumeration via `/?author=1` endpoint
- Weak admin passwords
- Exposed `wp-config.php` or backup files
- Timthumb vulnerability (remote file inclusion)

**Defense:**
- Keep WordPress core, plugins, and themes updated
- Use security plugin (Wordfence, iThemes Security)
- Hide WordPress version (`remove_action('wp_head', 'wp_generator')`)
- Rename or protect `wp-login.php`; limit login attempts
- Disable user enumeration (block `?author=` queries)

---

### JoomScan — Joomla Scanner

```bash
# Install
sudo apt install joomscan -y

# Basic scan
joomscan -u http://target.com

# Enumerate components (plugins)
joomscan -u http://target.com --enumerate-components

# Full enumeration
joomscan -u http://target.com -ec

# Output report
joomscan -u http://target.com --output /tmp/joomscan_report
```

**Weakness exposed:**
- Outdated Joomla version
- Vulnerable components/extensions
- Admin panel exposed at `/administrator`
- Directory listing on component folders
- SQL injection in extensions

**Defense:**
- Update Joomla core and all extensions
- Move/protect administrator panel
- Use Joomla security extensions (RSFirewall, Admin Tools)

---

### Droopescan — Drupal / SilverStripe Scanner

```bash
# Install
sudo apt install droopescan -y
# Or via pip:
pip3 install droopescan

# Scan Drupal
droopescan scan drupal -u http://target.com

# Verbose output
droopescan scan drupal -u http://target.com -v

# SilverStripe
droopescan scan silverstripe -u http://target.com

# Save output
droopescan scan drupal -u http://target.com > /tmp/drupal_scan.txt
```

**Weakness exposed:**
- Drupal core version → Drupalgeddon2 (CVE-2018-7600) if unpatched — unauthenticated RCE
- Installed modules with known CVEs
- Admin panel exposure

**Defense:**
- Apply Drupal security advisories immediately (Drupalgeddon patches are critical)
- Remove unused modules
- Use Drupal's Security Review module

---

### CMSmap — Multi-CMS Scanner

```bash
# Install
sudo apt install cmsmap -y
# Or:
git clone https://github.com/Dionach/CMSmap /opt/cmsmap

# Auto-detect CMS and scan
cmsmap http://target.com

# Specific CMS
cmsmap http://target.com -f W   # WordPress
cmsmap http://target.com -f J   # Joomla
cmsmap http://target.com -f D   # Drupal
cmsmap http://target.com -f M   # Moodle

# With exploit search
cmsmap http://target.com -e

# Output to file
cmsmap http://target.com -o /tmp/cmsmap_out.txt
```

---

### Moodlescan — Moodle LMS Scanner

```bash
# Install
git clone https://github.com/inc0d3/moodlescan /opt/moodlescan
cd /opt/moodlescan
python3 moodlescan.py -u http://target.com/moodle/

# Enumerate version and plugins
python3 moodlescan.py -u http://target.com -a
```

**Weakness exposed:** Moodle RCE via quiz essay question (CVE-2019-3906), SSRF, auth bypass

---

### Hands-On Lab Scenario

**Target:** A local WordPress install on DVWA/Metasploitable or test on http://testphp.vulnweb.com

```bash
# Step 1 — Identify CMS
whatweb http://target.com
# WhatWeb fingerprints: WordPress, Joomla, Drupal, etc.

# Step 2 — WordPress full enum
wpscan --url http://target.com -e u,ap,at --api-token YOUR_TOKEN \
  -o /tmp/wpscan_full.json --format json

# Step 3 — Parse users from output
cat /tmp/wpscan_full.json | python3 -c "import json,sys; d=json.load(sys.stdin); [print(u) for u in d.get('users',{}).keys()]"

# Step 4 — Brute-force login
wpscan --url http://target.com --usernames admin,editor \
  --passwords /usr/share/wordlists/rockyou.txt

# Step 5 — After login: install malicious plugin (PHP reverse shell)
# Admin → Plugins → Add New → Upload Plugin → shell.zip
# Activate → trigger via browser → Meterpreter session
```

---

## Security Weaknesses Summary

| Weakness | Impact | Mitigation |
|----------|--------|-----------|
| Outdated plugins | Plugin CVE exploitation, RCE | Auto-update plugins; remove unused |
| User enumeration via `?author=` | Username list for brute-force | Block author enum redirect |
| Weak admin password | Brute-force login | Strong password + 2FA + login limit |
| Drupalgeddon (unpatched) | Unauthenticated RCE | Apply security advisories immediately |
| WordPress version exposed | Targeted exploit selection | Remove generator meta tag |
| File manager plugins enabled | Web shell upload | Disable file manager plugins |
