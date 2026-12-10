# [Lab/Room Name] — Walkthrough & Security Report

| Metadata | Details |
| :--- | :--- |
| **Platform** | [e.g., TryHackMe / PortSwigger Web Academy / CyLab Academy] |
| **Category** | [e.g., Web Application Security / Network Exploitation / Forensics] |
| **Difficulty** | [e.g., Easy / Apprentice] |
| **Target / Scope** | `[Target IP or URL]` |
| **Date Completed** | YYYY-MM-DD |
| **Key Concepts** | [e.g., SQL Injection, Privilege Escalation, Nmap, Burp Suite] |

---

## 1. Executive Summary
*Provide a brief, 2–3 sentence overview of the lab objective, the core vulnerability discovered, and the final outcome (e.g., obtaining root access or extracting sensitive data).*

> **Objective:** [State the primary goal of the lab.]  
> **Outcome:** [State what was achieved and the security impact.]

---

## 2. Reconnaissance & Enumeration
*Detail the initial information-gathering phase, including open ports, services, and application behavior.*

* **Tools Used:** `[e.g., Nmap, Gobuster, Burp Suite]`
* **Findings:**
  * `[Port/Endpoint 1]`: [Description of service/version/behavior]
  * `[Port/Endpoint 2]`: [Description of service/version/behavior]

```bash
# Example command used during enumeration
nmap -sC -sV -oN initial_scan.txt <TARGET_IP>
```

---

## 3. Vulnerability Analysis & Exploitation
*Walk through the step-by-step process of identifying and exploiting the weakness.*

### Step 1: Identifying the Vulnerability
[Explain how you found the flaw—e.g., analyzing source code, testing input parameters, or discovering misconfigurations.]

### Step 2: Crafting the Exploit / Payload
[Explain the payload or technique used to exploit the vulnerability.]

```http
# Example payload or HTTP request
GET /vulnerable-endpoint?id=1' OR 1=1-- HTTP/1.1
Host: target.local
```

### Step 3: Post-Exploitation / Privilege Escalation *(If Applicable)*
[Briefly describe how you escalated privileges or retrieved the final flag/proof.]

* **Proof / Flag:** `[REDACTED or Flag Format, e.g., THM{...}]`

---

## 4. Remediation & Defense
*Outline how a developer or system administrator should fix the vulnerability to secure the system.*

* **Primary Fix:** [e.g., Implement parameterized queries / prepared statements to prevent SQL injection.]
* **Defense-in-Depth:** [e.g., Apply the principle of least privilege, update outdated software versions, or enforce strict input validation.]

---

## 5. Key Takeaways
*Summarize 1–3 lessons learned from this lab for future reference.*

* [Takeaway 1: e.g., Always enumerate non-standard HTTP ports thoroughly.]
* [Takeaway 2: e.g., Understanding how backend databases parse raw input is critical for crafting bypasses.]

----
