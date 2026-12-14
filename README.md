<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" alt="Kaan Gümüş, offensive security" width="100%">
</picture>

I work in offensive security: Active Directory, web applications, internal networks.
If a step repeats often enough, it becomes a small tool here.

---

## Projects

**[palm](https://github.com/kaaangumus/palm)** (Go) takes subdomain lists from
`subfinder`, `assetfinder` or a file and returns what is actually alive, with status,
title and server, plus hostnames that look like takeover candidates. Latest release:
0.7.7.

```text
$ subfinder -d example.com -silent | palm -status
https://api.example.com [200 | ip=104.20.23.154]
https://app.example.com [302 | ip=172.66.147.243]
```

**[montana-framework](https://github.com/kaaangumus/montana-framework)** (Go) is a local
exploit search for Kali in the spirit of searchsploit. The index ships with the repository,
so it works without network access.

**[php2shell-kit](https://github.com/kaaangumus/php2shell-kit)** (Python) wraps the
php2shell toolkit (CVE-2026-109618, CVE-2026-109619) behind a single command: version
detection, profile selection, and a Docker lab for testing.

**[flask-ssti-lab](https://github.com/kaaangumus/flask-ssti-lab)** is a deliberately
vulnerable Flask app for practicing server-side template injection locally.

---

## Writing

Field notes on web security, defense and research, in Turkish:
[kaangumus.ninja](https://kaangumus.ninja)

> Open to penetration testing and red team engagements. The fastest way to reach me is
> [LinkedIn](https://www.linkedin.com/in/kaaangumus/).
