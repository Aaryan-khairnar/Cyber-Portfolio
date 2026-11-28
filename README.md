# Cyber-Portfolio

A consolidated index of my cybersecurity labs and write-ups: offensive security (Active Directory, exploit development, network pentesting), defensive security (SOC monitoring with the Elastic Stack), and infrastructure/identity projects (SSO, monitored deployments). My flagship project, **PRIONYX**, has its own repository and is linked below.

Resume: [resume link] · LinkedIn: [linkedin.com/in/aaryankhairnar](https://linkedin.com/in/aaryankhairnar) · TryHackMe: [tryhackme.com/p/bhairoba](https://tryhackme.com/p/bhairoba)

---

## Flagship Project

### [PRIONYX](https://github.com/Aaryan-khairnar/PRIONYX) — Linux System Enumeration & Security Triage Tool (C)
A modular C tool for Linux incident response and post-compromise triage. Flags SUID/SGID misconfigurations, insecure file permissions, and suspicious processes as privilege-escalation paths, and produces severity-scored findings.
**Stack:** C, Linux syscalls/`/proc`

---

## Labs & Write-ups

| Project | Description | Stack |
|---|---|---|
| [**soc-lab**](https://github.com/Aaryan-khairnar/soc-lab) | SOC monitoring lab: Elasticsearch, Kibana, and Elastic Agent (via Fleet) deployed against a Sysmon-instrumented Windows 11 VM, with System, Windows, and Elastic Defend integrations configured for alerting. | Elastic Stack, Docker, Sysmon |
| [**AD-lab-setup**](https://github.com/Aaryan-khairnar/AD-lab-setup) | Windows Server 2019 Active Directory lab (`evilcorp.lab`) with a Domain Controller and two domain-joined Windows 10 clients. Users and service accounts are split across Dev, HR, Finance, Marketing, IT, and Services OUs, with Group Policy Objects (e.g., Control Panel restriction) authored and verified. | Windows Server 2019, Active Directory, GPO |
| [**vulnserver_buffer_overflow**](https://github.com/Aaryan-khairnar/vulnserver_buffer_overflow) | Stack-based buffer overflow exploit development against Vulnserver's TRUN command: fuzzing, bad-character analysis, locating a JMP ESP return address with mona.py, and building a working exploit to control EIP. | Python, Immunity Debugger, mona.py |
| [**metasploitable-pentest**](https://github.com/Aaryan-khairnar/metasploitable-pentest) | Penetration testing notes and exploitation write-ups against Metasploitable 2 and Metasploitable 3: reconnaissance, enumeration, exploitation, privilege escalation, and post-exploitation. | Metasploit, Nmap |
| [**keycloak-sso**](https://github.com/Aaryan-khairnar/keycloak-sso) | End-to-end Single Sign-On environment using Keycloak as Identity Provider (OpenID Connect) across three stacks — Drupal, Django, and a custom PHP app — deployed on a production-style setup (reverse proxy, SSL, MariaDB). | Keycloak, Drupal, Django, PHP, MariaDB |
| [**blog-deploy**](https://github.com/Aaryan-khairnar/blog-deploy) | Self-hosted blog served via Nginx and exposed through a Cloudflare Tunnel, with a separated public/private endpoint design and a Prometheus + Grafana observability stack monitoring service health. | Nginx, Cloudflare Tunnel, Prometheus, Grafana |
| [**cheatsheets**](https://github.com/Aaryan-khairnar/cheatsheets) | Personal penetration-testing cheatsheets, covering commonly used enumeration and exploitation commands. | Markdown |

---

## Skills Demonstrated Across These Projects

- **Offensive Security:** Active Directory enumeration and GPO administration, network/web penetration testing, buffer overflow exploit development, OSINT
- **Defensive Security / SOC:** SIEM deployment and configuration (Elastic Stack), endpoint telemetry (Sysmon), alert triage workflows
- **Systems & Infrastructure:** Linux, Windows Server, Docker, Nginx, identity and access management (Keycloak/OIDC), observability (Prometheus/Grafana)
- **Programming:** C, Python, Bash

## Certifications & Achievements

- ISC2 Certified in Cybersecurity (CC) — Provisionally Passed
- Winner and Best Red Team, Craccon Cyber War CTF 2026
- Semi-Finalist (Rank 13), Cyber Kushti Hackathon
- Top 5% on TryHackMe

## Contact

- Email: aaryankhairnar.amk@gmail.com
- LinkedIn: [linkedin.com/in/aaryankhairnar](https://linkedin.com/in/aaryankhairnar)
- GitHub: [github.com/Aaryan-khairnar](https://github.com/Aaryan-khairnar)
