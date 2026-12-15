# Nishad Khobragade

Offensive security in Cardiff, UK. I work full attack chains against Active Directory and Linux in the lab, build the tooling that strips the repetitive parts out of a test, and write the work up so the fix is as clear as the exploit.

### Portfolio: **[kraton17.github.io](https://kraton17.github.io)**

I hold an MSc Cyber Security and Technology from Cardiff University (2025 to 2026), awarded with Distinction. I am looking for a **junior security analyst, SOC analyst or junior penetration tester** role anywhere in the UK, and I am available to start immediately.

**Start here:** [Titanic, written up as a client penetration test report](https://github.com/Kraton17/hackthebox-writeups/blob/main/reports/Titanic-Report.md). The same machine as the walkthrough, rewritten for a reader who has to decide what to fix and in what order: scope, a findings table with CVSS v3.1 vectors and CWE references, impact and remediation per finding, and the one root cause to fix first.

---

## The evidence

- **Hack The Box:** Professional rank, Level 60, **57 machines owned**, Active Directory track completed. Full domain compromise chains, including Kerberoasting a privileged SPN and cracking the TGS offline, ADCS abuse (ESC4) with Certipy, GenericAll abused into resource based constrained delegation, LAPS retrieval through group membership, and SeBackupPrivilege with DiskShadow to extract NTDS.dit.
- **TryHackMe:** Offensive Pentesting path completed.
- **I built the domain I attack.** A Windows Active Directory domain stood up from scratch: domain controller, member servers, joined workstations. I work misconfigurations I introduced myself, which is why I can explain how one arises in a real estate and how an infrastructure team would fix it, not only how to exploit it.
- **A real finding, outside the lab.** As a customer of a consumer booking platform I found that its pricing controls could be bypassed on my own booking: the price could be altered and the booking period extended without limit. I assessed the financial risk and reported it to the company by email. No response was received and the remediation status is unknown.

## What I have published

| Repository | What it is |
|---|---|
| [hackthebox-writeups](https://github.com/Kraton17/hackthebox-writeups) | Retired machine writeups that explain the reasoning behind each step rather than listing commands, plus the client format report above. |
| [loothound](https://github.com/Kraton17/loothound) | Offline, dependency free Python triage for post exploitation. Identifies hashes and credential material from the context around them, generates the matching crack command, and turns an Nmap scan into a per service enumeration plan. 66 tests, CI on three Python versions. |
| [ad-attack-to-detection](https://github.com/Kraton17/ad-attack-to-detection) | Twenty Active Directory and Linux techniques, each paired with the artefact it leaves and the detection that catches it. Every linked Sigma rule was opened and read before it was described. |
| [mailexposure](https://github.com/Kraton17/mailexposure) | Browser extension that maps the email addresses an organisation exposes on its own public website, for authorised reconnaissance and exposure reviews. 133 unit tests plus a Playwright browser test, with the network boundary written down. |
| [PWSC](https://github.com/Kraton17/PWSC-Password-Strength-Checker) | Python CLI that scores a password with zxcvbn, estimates crack time, and checks Have I Been Pwned by k anonymity so only five characters of a hash ever leave the machine. |

## Also

- **MSc dissertation, PrivBot.** A Linux privilege escalation tool I designed and directed: an 84 rule deterministic engine across eight vulnerability families, with an optional evidence grounded LLM layer that cannot invent a finding. Evaluated by ablation across three modes to measure what the AI layer adds on top of a core that works with the AI switched off. The repository is not public.
- **Cybersecurity intern, Caze Labs, Bengaluru** (April to July 2024). Triaged behavioural anomalies surfaced by UEBA workflows and validated each one with senior engineers before escalation.
- Volunteer crew at **BSides Bristol**, **BSides Cheltenham** and **CSides Weston super Mare**, and crewing **BSides London** next. Member of the winning team in Cardiff University's internal Capture the Flag competition.

## Contact

[Portfolio](https://kraton17.github.io) | [LinkedIn](https://linkedin.com/in/nishadkhobragade) | [Hack The Box](https://app.hackthebox.com/public/users/1308428) | [TryHackMe](https://tryhackme.com/p/Kraton17) | nishadkhobragade78@gmail.com
