# Case Study: [Topic / Lab Title]

| Metadata | Details |
| :--- | :--- |
| **Platform** | [e.g., TryHackMe / CyLab Academy / PortSwigger] |
| **Module / Path** | [e.g., Pre-Security / Cybersecurity 101] |
| **Domain** | [e.g., Authentication Security / Cryptography / Network Defense] |
| **Difficulty** | Beginner / Conceptual |
| **Date Completed** | YYYY-MM-DD |

---

## 1. Objective & Scenario
> Briefly summarize the goal of the case study and the real-world security problem it addresses (2–3 sentences).

* **Core Problem:** [e.g., Weak user passwords exposing accounts to credential stuffing and brute-force attacks.]
* **Goal:** [e.g., Evaluate password entropy, analyze cracking resistance, and define defensive authentication policies.]

---

## 2. Key Concepts Covered
Define the foundational security terms and mechanisms learned in this module:

* **[Term 1, e.g., Password Entropy]:** Plain-language definition and why it matters.
* **[Term 2, e.g., Brute-Force vs. Dictionary Attack]:** How attackers exploit predictable patterns.
* **[Term 3, e.g., Salting & Hashing]:** How systems securely store credentials.

---

## 3. Case Analysis & Practical Observations
Document the specific examples, comparisons, or exercises performed during the study.

### Comparison / Test Breakdown
| Test Case / Scenario | Input / Configuration | Observed Outcome / Risk Level |
| :--- | :--- | :--- |
| **Weak Pattern** | `Password123!` (12 chars, common base) | **Critical Risk:** Cracked instantly via dictionary + rule-based mutations. |
| **Strong Passphrase** | `correct-horse-battery-staple` (28 chars) | **Low Risk:** High entropy; exponentially increases offline cracking time. |

### Evidence & Screenshots
*Add relevant screenshots from password checkers, login portals, or resource monitors saved in your `assets/` folder.*

![Descriptive Alt Text] (assets/screenshot-name.png)
*Caption: Briefly explain what this screenshot demonstrates.*

---

## 4. Mitigation & Defensive Best Practices
Summarize actionable security controls to prevent the risks analyzed above:

1. **Enforce Multi-Factor Authentication (MFA):** Blocks unauthorized access even if credentials are compromised.
2. **Adopt Passphrases & Password Managers:** Prioritize length (14+ characters) and uniqueness over complex character substitutions.
3. **Implement Account Lockout & Rate Limiting:** Mitigates online brute-force attempts on login endpoints.
4. **Screen Against Breached Databases:** Block known compromised passwords during registration (per NIST SP 800-63B guidelines).

---

## 5. Key Takeaways
* **[Takeaway 1]:** [One-sentence summary of your biggest insight from this lab.]
* **[Takeaway 2]:** [One-sentence summary of how this applies to real-world defense or red teaming.]