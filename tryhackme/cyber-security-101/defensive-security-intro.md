# Defensive Security Intro

| | |
|---|---|
| **Platform** | TryHackMe |
| **Path / module** | Cyber Security 101 · Start Your Cyber Security Journey |
| **Completed** | 2026-12-04 |
| **Content policy** | Active room: concept notes only, no answers or flags |

## Summary

An overview of the main defensive security functions, followed by a short simulated SIEM exercise: triaging an alert related to suspicious login activity and taking containment action.

## Key concepts

- **Security Operations Center (SOC).** The team that monitors an organisation's systems and networks, usually 24/7, to detect, analyse and respond to security incidents. Work is commonly split into tiers: L1 triages alerts, L2 investigates and responds, L3 hunts threats and engineers detections.
- **Threat intelligence.** Information about threats that has been collected, analysed and put in context: who the attackers are, which techniques they use (TTPs) and which indicators they leave (IPs, domains, file hashes). Its purpose is to support decisions, for example whether the IP in an alert is known to be malicious.
- **DFIR (Digital Forensics and Incident Response).**
  - *Digital forensics* reconstructs what happened from evidence such as disk images, memory and logs.
  - *Incident response* follows a defined process to contain, eradicate and recover from an incident. NIST SP 800-61 describes the phases: preparation; detection and analysis; containment, eradication and recovery; post-incident activity.
- **Malware analysis.** Examining a malicious program to understand what it does.
  - *Static analysis:* without running it (hashes, strings, file structure).
  - *Dynamic analysis:* running it in an isolated sandbox and observing its behaviour.
  - The output is indicators of compromise (IOCs) and detection opportunities.
- **SIEM (Security Information and Event Management).** Collects and centralises logs from many sources, normalises them, **correlates** events and **raises alerts**. The SIEM detects. The response is carried out by the analyst, an EDR or a SOAR playbook.

## SOC relevance

This room maps directly to the daily L1 workflow: an alert appears in the SIEM, the analyst decides whether it is a true or false positive, contains the threat if needed and documents the case so it can be escalated or closed.

## Exercise (summary)

In the simulated SIEM I worked through a login-related alert, applied containment and documented the incident.

## How I would handle this in a real SOC

For a suspicious login alert (for example, many failed attempts followed by a success):

1. **Validate the alert:** review the raw events. Count the failed and successful logons, check the timeframe and the affected account(s).
2. **Enrich:** check the source IP's reputation and geolocation with threat intelligence, and whether the IP is internal, a known VPN or a known user location.
3. **Assess impact:** if a logon succeeded, review what the account did afterwards (new sessions, privilege changes, data access).
4. **Contain, proportionate to the risk:**
   - block the malicious source IP at the firewall;
   - if the account may be compromised, disable it or force a password reset and revoke active sessions, coordinating with the account owner.
5. **Document:** a short incident report with a timeline, indicators, actions taken and a recommendation (for example, MFA or an account lockout policy).
6. **Escalate** to L2 if there is evidence of successful compromise.

## MITRE ATT&CK

| Tactic | Technique | ID |
|---|---|---|
| Credential Access | Brute Force | T1110 |
| Initial Access | Valid Accounts | T1078 |

## Takeaways

- A SIEM alert is a starting point, not a conclusion: validate and enrich it before acting.
- Containment should match the evidence. Blocking an IP and disabling an account have different impacts on the business.
- This matches my internship at Sothis, where I monitored alerts and took part in incident investigations under supervision. The next step is practising the full cycle (detection, investigation, report) in my own labs.
