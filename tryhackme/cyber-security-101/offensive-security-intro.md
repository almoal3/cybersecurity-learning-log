# Offensive Security Intro

| | |
|---|---|
| **Platform** | TryHackMe ([room](https://tryhackme.com/room/offensivesecurityintroc101)) |
| **Path / module** | Cyber Security 101 · Start Your Cyber Security Journey |
| **Completed** | 2026-11-08 |
| **Content policy** | Active room: concept notes only, no answers or flags |

## Summary

An introduction to offensive security through a fictional online bank. The room uses directory enumeration to find a page that is not linked anywhere and shows what happens when that page is not protected.

## Key concepts

- **Offensive vs defensive security.** Offensive security tests systems the way an attacker would, so weaknesses are found and fixed before real attackers find them. Defensive security prevents, detects and responds to attacks.
- **Directory enumeration.** `dirb` requests thousands of common paths (`/admin`, `/backup`, `/login`…) from a wordlist and reports which ones exist. Attackers use it to look beyond the visible site for sensitive pages and files.
- **Security through obscurity is not a control.** An unlinked page is still reachable. If it exists, it will eventually be found.
- **Broken access control.** The bank exposed an administrative function to anyone who knew the URL, with no authentication or authorisation. It is the top category in the OWASP Top 10:2025 (A01).

## Tools

| Tool | Purpose |
|---|---|
| `dirb` | Wordlist-based discovery of web directories and files |

## SOC relevance

Directory enumeration leaves a clear trace in web server and WAF logs: one source IP generating a burst of requests to many different paths, most of them returning **404**, followed by a few **200** responses. That pattern is a common detection rule and an early sign of reconnaissance.

## How I would handle this in a real SOC

1. **Detect:** alert on a high rate of 404 responses from a single source in a short time window.
2. **Triage:** check the source IP's reputation (threat intelligence, e.g. VirusTotal or AbuseIPDB) and whether it belongs to an authorised scanner or penetration test.
3. **Scope:** review which paths returned **200** and whether any of them expose sensitive functions or data.
4. **Contain:** block or rate-limit the source at the WAF or firewall if it is not authorised.
5. **Escalate:** report any exposed page to the application owner. The real fix is authentication and server-side role checks, not hiding the URL.

## MITRE ATT&CK

| Tactic | Technique | ID |
|---|---|---|
| Reconnaissance | Active Scanning: Wordlist Scanning | T1595.003 |

## Takeaways

- Hidden is not protected. Every sensitive route needs authentication **and** authorisation enforced on the server.
- This is the same flaw I demonstrated in my final degree project ([tfg-dast-owasp-zap](https://github.com/almoal3/tfg-dast-owasp-zap)), where `/admin` was reachable without a session and an automated DAST scan did not flag it.
