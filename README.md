# My Cybersecurity Portfolio

![Cybersecurity](https://img.shields.io/badge/Focus-Cybersecurity-1f6feb)
![Documentation](https://img.shields.io/badge/Format-Markdown-8957e5)
![Learning](https://img.shields.io/badge/Status-In%20Progress-orange)

## Overview

**My CyberSecurity Portfolio** is a structured collection of cybersecurity study notes, lab reports, CTF write-ups, case analyses, command references, and learning resources. It documents hands-on work across defensive security, offensive security, Linux, networking, web application security, forensics, authentication, and incident analysis.

The repository is designed as both a personal knowledge base and a professional portfolio. It emphasizes practical evidence, clear methodology, remediation guidance, and reproducible concepts while keeping completed exercises and sensitive lab details clearly organized.

> [!IMPORTANT]
> The techniques and commands documented here are intended for authorized labs, local environments, training platforms, and systems you own or have explicit permission to test.

## Repository at a Glance

| Area | Purpose |
|---|---|
| [A'sNotebook](./A'sNotebook) | Structured study notes covering cybersecurity fundamentals, Linux, networking, and SQL injection |
| [A'sDiary](./A'sDiary) | Personal command and tool references used during labs and exercises |
| [tryhackme](./tryhackme) | TryHackMe room notes and the 2026 Advent of Cyber write-ups |
| [picoCTF](./picoCTF) | picoCTF learning material and the Beginner's Guide to CTF sections |
| [portswigger-web-academy](./portswigger-web-academy) | PortSwigger Web Security Academy notes and SQL injection study material |
| [Lab-WriteUps](./Lab-WriteUps) | Technical walkthroughs for hands-on laboratory exercises |
| [CTFs-WriteUps copy](./CTFs-WriteUps%20copy) | Capture-the-Flag challenge analyses and write-up templates |
| [CaseStudy-WriteUps](./CaseStudy-WriteUps) | Scenario-based security case studies, findings, and defensive conclusions |
| [privateSpace](./privateSpace) | Draft templates, personal lab planning, and workspace organization |

## Learning Tracks

### Foundations and Core Concepts

The **A'sNotebook** collection contains in-depth learning notes from cybersecurity paths and platform modules, including:

- Offensive and defensive security fundamentals
- Linux commands, permissions, shell operations, and remote administration
- Networking concepts and security terminology
- Search and reconnaissance skills
- SQL injection detection and exploitation concepts
- Remediation and defensive considerations

See [A'sNotebook/CyS-Notes_CyberSecurity101Path.md](./A'sNotebook/CyS-Notes_CyberSecurity101Path.md) and [A'sNotebook/CyS-Notes_SQLi.md](./A'sNotebook/CyS-Notes_SQLi.md).

### TryHackMe

The [TryHackMe section](./tryhackme) includes Cybersecurity 101 exercises and a complete 15-day Advent of Cyber 2026 collection. The write-ups cover practical topics such as Windows user accounts, phishing analysis, suspicious activity, password security, log analysis, and defensive investigation workflows.

- [TryHackMe index](./tryhackme/INDEX.md)
- [Advent of Cyber 2026](./tryhackme/aoc-2026)
- [Cybersecurity 101 write-up](./tryhackme/cybersecurity-101/CYS101-~.md)

### CTF and Web Security

The CTF material focuses on problem-solving methodology, evidence capture, command usage, and clear flag verification.

- [picoCTF index](./picoCTF/INDEX.md)
- [picoCTF Beginner's Guide](./picoCTF/The-Beginner's-Guide-to-the-CTFS)
- [PortSwigger Web Academy index](./portswigger-web-academy/INDEX.md)
- [SQL injection notes](./portswigger-web-academy/sql-injection/SQLi-~.md)

### Lab and Case Study Reports

The report directories provide consistent formats for turning exercises into professional documentation:

- Objectives and scenario context
- Reconnaissance and enumeration results
- Vulnerability analysis and exploitation
- Evidence and observed outcomes
- Privilege escalation or post-exploitation where applicable
- Remediation and defense-in-depth recommendations
- Key takeaways and lessons learned

Reusable formats are available in [lab-writeup-templates.md](./privateSpace/lab-writeup-templates.md) and [case-study-template.md](./privateSpace/case-study-template.md).

## Tools and Techniques

The repository references a broad range of security tools and concepts, including:

- **Network and enumeration:** Nmap, Zenmap, Netcat, Gobuster, Dirb, Dirbuster, WHOIS, Dig
- **Web security:** Burp Suite, Hydra, SQL injection testing
- **Password and authentication:** Hydra, John the Ripper, Hashcat
- **Forensics and analysis:** Autopsy, Wireshark, TCPDump
- **OS and systems:** Linux fundamentals, SSH, Windows Local Users and Groups, Event Viewer
- **Defensive and intelligence resources:** Shodan, VirusTotal, CVE and CVSS databases

Tool and command references are maintained in [A'sDiary/tools/List-I.md](./A'sDiary/tools/List-I.md) and [A'sDiary/commands/List-I.md](./A'sDiary/commands/List-I.md).

## Repository Structure

```text
.
├── A'sDiary/
├── A'sNotebook/
├── CTFs-WriteUps copy/
├── CaseStudy-WriteUps/
├── Lab-WriteUps/
├── picoCTF/
├── portswigger-web-academy/
├── privateSpace/
├── tryhackme/
└── README.md
```

## Documentation Conventions

- Markdown is used for notes and reports.
- `INDEX.md` files are navigation pages for learning platforms or write-up collections.
- `~` in some file names identifies placeholder or evolving sections.
- Obsidian-compatible formatting and callouts may be used for personal study notes.
- Lab dates, target systems, credentials, and flags should be kept within the authorized training context.

## Suggested Reading Path

1. Start with [A'sNotebook/CyS-Notes_CyberSecurity101Path.md](./A'sNotebook/CyS-Notes_CyberSecurity101Path.md) for cybersecurity and Linux fundamentals.
2. Review the tool and command lists in [A'sDiary](./A'sDiary).
3. Explore the [picoCTF Beginner's Guide](./picoCTF/The-Beginner's-Guide-to-the-CTFS).
4. Study web exploitation concepts in [PortSwigger Web Academy](./portswigger-web-academy).
5. Use the [TryHackMe collection](./tryhackme) for applied, scenario-based learning.
6. Apply the templates in [privateSpace](./privateSpace) to create repeatable lab and case-study reports.

## Responsible Use

This portfolio is published for education and professional development. It does not grant permission to test a system. Before performing any security assessment:

- Obtain explicit authorization.
- Define the target scope and testing boundaries.
- Avoid destructive actions and unnecessary data access.
- Use isolated or purpose-built lab environments whenever possible.
- Follow applicable laws, organizational policies, and platform rules.
- Do not publish real passwords, tokens, personal data, or sensitive production information.

## License

Review the repository hosting page for license or reuse terms. If no license is present, assume that the content is intended for viewing and personal learning unless explicit permission is granted.

---

**Portfolio maintained as an evolving record of cybersecurity learning, hands-on practice, and professional growth.**