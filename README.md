<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" alt="Kaan Gümüş, offensive security" width="100%">
</picture>

I'm a penetration tester and red teamer. I spend most of my time on Active Directory
attack paths, web application assessments and internal network pivots. I also work
SOC (L1) triage: alert investigation, log analysis, IOC validation and ticket escalation.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/h-projects-dark.svg">
  <img src="assets/h-projects-light.svg" alt="01 — Selected work: Projects" width="100%">
</picture>

### [palm](https://github.com/kaaangumus/palm)

`Go` · `MIT` · `v0.7.7`

Subdomain triage for bug bounty pipelines, between discovery and deeper testing. Reads
`subfinder`, `assetfinder` or a plain file, removes duplicates, checks DNS and HTTP
liveness, and flags takeover candidates across 37 provider fingerprints. Exports text,
JSONL, JSON, XML or HTML.

```bash
go install github.com/kaaangumus/palm@latest
```

`palm -update` downloads the release asset for your platform, verifies it against
`checksums.txt` and swaps the running binary in place. Prebuilt darwin, linux and windows
binaries (amd64/arm64) are on the releases page.

### [montana-framework](https://github.com/kaaangumus/montana-framework)

`Go` · `GPL-3.0`

Offline exploit lookup for Kali in the spirit of `searchsploit`. Ships 39,408 records
together with the matching local archive, so search by keyword, CVE, platform, category
or ID works without a network connection. It reads metadata only and never executes
exploit code.

```bash
montana -q "apache rce"
```

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/h-stack-dark.svg">
  <img src="assets/h-stack-light.svg" alt="02 — Field kit: Stack" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stack-dark.svg">
  <img src="assets/stack-light.svg" alt="Stack: red team, Active Directory, web, SOC L1, detection, environment and code tools" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/h-writing-dark.svg">
  <img src="assets/h-writing-light.svg" alt="03 — Turkish notes: Writing" width="100%">
</picture>

Turkish field notes on web security and Active Directory: PHP2Shell, Kerberoasting,
LSASS dump methods, PingCastle AD audits and subdomain recon with `palm`.

---

[kaangumus.ninja](https://kaangumus.ninja) · [LinkedIn](https://www.linkedin.com/in/kaaangumus/)
