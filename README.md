<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" alt="Kaan Gümüş, offensive security" width="100%">
</picture>

Penetration tester and red teamer working on Active Directory attack paths, web
application assessments and internal network pivots. I also do SOC (L1) triage: alert
investigation, log analysis, IOC validation and ticket escalation.

---

## Projects

### [palm](https://github.com/kaaangumus/palm)

<sub>Go · MIT · v0.7.7</sub>

Subdomain triage for bug bounty pipelines, between discovery and deeper testing. Reads
`subfinder`, `assetfinder` or a plain file, removes duplicates, checks DNS and HTTP
liveness, and flags takeover candidates across 37 provider fingerprints. Output works in
terminals and pipelines: text, JSONL, JSON, XML or HTML.

Release binaries for darwin, linux and windows (amd64/arm64) ship with SHA-256 checksums.
`palm -update` verifies and swaps the running binary in place;
`go install github.com/kaaangumus/palm@latest` is the alternative.

### [montana-framework](https://github.com/kaaangumus/montana-framework)

<sub>Go · GPL-3.0</sub>

Offline exploit search for Kali in the spirit of `searchsploit`. Ships a local index of
39,408 records and the matching exploit archive, so lookups by keyword, CVE, platform,
category or ID work without network access. It reads metadata only and never executes
exploit code.

---

## Stack

| Focus | Tools and scope |
| :--- | :--- |
| **Red team** | Active Directory attack paths, pivoting, privilege escalation, engagement reporting |
| **Active Directory** | BloodHound, NetExec, Impacket |
| **Web** | <img src="https://cdn.simpleicons.org/burpsuite/6b7280" width="15" height="15" alt=""> Burp Suite |
| **SOC (L1)** | Alert triage, log analysis, IOC validation, ticket escalation |
| **Detection** | <img src="https://cdn.simpleicons.org/splunk/6b7280" width="15" height="15" alt=""> Splunk, <img src="https://cdn.simpleicons.org/wireshark/6b7280" width="15" height="15" alt=""> Wireshark, <img src="https://cdn.simpleicons.org/virustotal/6b7280" width="15" height="15" alt=""> VirusTotal |
| **Environment** | <img src="https://cdn.simpleicons.org/kalilinux/6b7280" width="15" height="15" alt=""> Kali Linux, <img src="https://cdn.simpleicons.org/docker/6b7280" width="15" height="15" alt=""> Docker |
| **Code** | <img src="https://cdn.simpleicons.org/python/6b7280" width="15" height="15" alt=""> Python, <img src="https://cdn.simpleicons.org/go/6b7280" width="15" height="15" alt=""> Go, <img src="https://cdn.simpleicons.org/php/6b7280" width="15" height="15" alt=""> PHP, PowerShell, <img src="https://cdn.simpleicons.org/gnubash/6b7280" width="15" height="15" alt=""> Bash |

---

## Writing

Turkish field notes on web security and Active Directory, including PHP2Shell,
Kerberoasting and LSASS dump methods.

---

[kaangumus.ninja](https://kaangumus.ninja) · [LinkedIn](https://www.linkedin.com/in/kaaangumus/)
