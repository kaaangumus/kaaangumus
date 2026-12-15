<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" alt="Kaan Gümüş, offensive security" width="100%">
</picture>

Penetration tester and red teamer. Most of my work is Active Directory attack paths, web
application assessments and internal network pivots.

Most of the tools here started as a script I kept rewriting during engagements. They stay
small on purpose.

---

## Projects

**[palm](https://github.com/kaaangumus/palm)** `Go` — Subdomain triage for bug bounty
pipelines. Reads `subfinder`, `assetfinder` or file input, deduplicates, checks liveness
and flags takeover candidates. `v0.7.7`

```text
$ subfinder -d example.com -silent | palm -status
https://api.example.com [200 | ip=104.20.23.154]
https://app.example.com [302 | ip=172.66.147.243]
```

**[montana-framework](https://github.com/kaaangumus/montana-framework)** `Go` — Offline
exploit search for Kali. A local, searchable index in the spirit of searchsploit; the
repository ships the index so it works without network access.

**[php2shell-kit](https://github.com/kaaangumus/php2shell-kit)** `Python` — A single
command around the php2shell toolkit (CVE-2026-109618, CVE-2026-109619): version
detection, profile dispatch and a Docker lab for testing.

**[flask-ssti-lab](https://github.com/kaaangumus/flask-ssti-lab)** `Flask` — A small,
deliberately vulnerable app for repeating SSTI work without rebuilding a lab.

---

## Writing

Turkish field notes on web security, defense and research:
[kaangumus.ninja](https://kaangumus.ninja)

> Available for penetration testing and red team engagements.
> The fastest way to reach me is [LinkedIn](https://www.linkedin.com/in/kaaangumus/).
