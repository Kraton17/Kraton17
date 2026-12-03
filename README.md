# Nishad Khobragade

Offensive security practitioner in Cardiff, UK. I work full attack chains against Active Directory and Linux in the lab, build the tooling that strips the repetitive parts out of a test, and write the work up so both the exploitation and the fix are clear. Looking for a junior role in penetration testing, red teaming or security, anywhere in the UK.

MSc Cyber Security and Technology, Cardiff University (2025 to 2026). Enrolled on PEN-200, sitting the OSCP exam in 2027.

## What I do

- Compromise chains, end to end. Hack The Box at Professional rank, Level 60, 57 machines owned, Active Directory track completed in 2026. Techniques I use and document include Kerberoasting, AS-REP roasting, ADCS abuse (ESC4), resource-based constrained delegation, LAPS retrieval and SeBackupPrivilege to NTDS.dit.
- Build the infrastructure I attack. A Windows Active Directory domain stood up from scratch (domain controller, member servers, joined workstations), so I work misconfigurations I introduced myself and understand how they arise in a real estate, not only how to exploit a pre-broken target.
- Find real flaws and report them. Found and validated a live business-logic vulnerability (a pricing-control bypass) on a production booking platform, then attempted responsible disclosure to the organisation. No acknowledgement was received and the remediation status is unknown.
- Ship tooling. Small, focused, offline tools in Python, released and unit tested.

## Tools and writeups

- [hackthebox-writeups](https://github.com/Kraton17/hackthebox-writeups): retired-machine writeups that explain the reasoning behind each step, not just the commands. Start with the [Titanic penetration test report](https://github.com/Kraton17/hackthebox-writeups/blob/main/reports/Titanic-Report.md), the same box written as a client deliverable: executive summary, a findings table with CVSS vectors and CWE references, impact and remediation per finding, and the single root cause to fix first.
- [loothound](https://github.com/Kraton17/loothound): offline, dependency-free Python toolkit for the repetitive parts of a test. It identifies hashes and files from context, pulls credentials out of tool output and source code, and turns an Nmap scan into a per-service enumeration plan. Unit tested.
- [mailexposure](https://github.com/Kraton17/mailexposure): browser extension for email reconnaissance, in the class of theHarvester. It crawls a target site, decodes obfuscated addresses, infers the organisation's email-naming convention to predict the addresses of people who do not publish one, and exports a GoPhish-ready list for a phishing simulation.
- [ad-attack-to-detection](https://github.com/Kraton17/ad-attack-to-detection): a reference that pairs 20 Active Directory and Linux privilege-escalation techniques with the artefacts they leave and the detection logic that catches them. One table per technique: the command an attacker runs, the evidence it writes, the event IDs and the Sigma rule. Every link verified.
- PrivBot (my MSc dissertation): a Linux privilege-escalation tool pairing an 84-rule deterministic engine across eight vulnerability families with an optional, evidence-grounded LLM layer that cannot invent a finding. Public release in preparation.

## Also

- Cybersecurity intern at Caze Labs, Bengaluru (April to July 2024): triaged behavioural anomalies in UEBA workflows and validated them with senior engineers before escalation.
- Volunteer crew at BSides Bristol and BSides Cheltenham (2026). Member of the winning team in Cardiff University's internal Capture the Flag competition.

## Site

Writeups, a client-format penetration test report, an Active Directory lab writeup and two things you can actually play with: [kraton17.github.io](https://kraton17.github.io)

## Contact

- [LinkedIn](https://www.linkedin.com/in/nishadkhobragade)
- [Hack The Box](https://app.hackthebox.com/public/users/1308428)
- nishadkhobragade78@gmail.com
