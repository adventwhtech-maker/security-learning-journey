# 04 — Tools Usage

Hands-on documentation for tools used in real penetration testing.  
Every tool practiced in actual lab environments, not just read about.

## Structure

```
04-tools-usage/
├── burpsuite/           # proxy, intercept, repeater, scanner, intruder
├── caido/               # fast Rust-based proxy + workflow
├── zap/                 # OWASP ZAP active + passive scanning
├── nmap/                # port scanning, service detection, NSE scripts
├── ffuf-gobuster/       # directory, file, subdomain fuzzing
├── python-scripts/      # custom tools built from scratch
└── wordlists/           # SecLists usage + custom list building
```

## Tool Workflow — Real Usage

**Burp Suite:**
```
Proxy → Intercept request → Send to Repeater
→ Modify parameter → Observe response
→ Send to Intruder for fuzzing
→ Identify vulnerability → Document
```

**Nmap Workflow:**
```
nmap -sn 192.168.1.0/24          # host discovery
nmap -p- --min-rate 5000 target   # all ports fast
nmap -sV -sC -p 80,443 target    # service + scripts
nmap --script vuln target         # vuln scan
```

**FFuF Workflow:**
```
ffuf -w /usr/share/seclists/Discovery/Web-Content/common.txt \
     -u https://target/FUZZ \
     -mc 200,301,302 \
     -o results.txt
```

**Python Custom Tools:**
```
→ param-finder.py     # discover hidden parameters
→ header-checker.py   # analyze security headers
→ subdomain-enum.py   # passive subdomain discovery
```

## Tools Status

| Tool | Version | Practice Status |
|------|---------|----------------|
| Burp Suite Community | Latest | Not started |
| Caido | Latest | Not started |
| OWASP ZAP | Latest | Not started |
| Nmap | Latest | Not started |
| FFuF | Latest | Not started |
| Gobuster | Latest | Not started |
| Python + Requests | 3.x | In progress |

## Resources
- portswigger.net/burp/documentation
- caido.io/docs
- github.com/danielmiessler/SecLists
- ffuf.me
