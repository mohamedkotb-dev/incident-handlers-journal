# 📓 Incident Handler's Journal

![Skill](https://img.shields.io/badge/Skill-Incident%20Documentation-blue)
![Topic](https://img.shields.io/badge/Topic-Phishing%20%26%20Ransomware-red)
![Method](https://img.shields.io/badge/Method-The%205%20W's-black)
![Type](https://img.shields.io/badge/Type-Scenario--based-lightgrey)

> A living log of the security incidents I analyze while studying for the Google Cybersecurity Certificate. Each entry follows the same format, so anyone can understand what happened in under two minutes. **New entries get added as I move through the course.**

Why a journal? In incident response, **if it isn't documented, it didn't happen**. Clear notes help the team investigate, report to the right people, and learn from the incident.

---

## 📂 Entries

| # | Incident | Date | Type |
|---|----------|------|------|
| [001](#entry-001-healthcare-phishing--ransomware-incident) | Healthcare clinic: phishing leads to ransomware | Dec 27, 2026 | Ransomware |
| 002 | Financial services: phishing with a malicious attachment (bfsvc.exe) | Jan 1, 2027 | Phishing / Malware |
| 003 | Suricata IDS: signature analysis (lab) | Jan 1, 2027 | Tool documentation |
| 004 | Packet capture with tcpdump / Wireshark (lab) | Jan 1, 2027 | Tool documentation |

---

## Entry 001: Healthcare Phishing & Ransomware Incident

### 📖 The Story

**Tuesday, 9:00 AM.** A small U.S. primary-care clinic starts its day. Then employees notice they can't open patient files. A ransom note appears on their screens: **everything is encrypted, pay up for the decryption key.**

Without records and software, the clinic **stops operating**. The team shuts down its systems and calls outside organizations for help.

The way in was ordinary: **phishing emails with a malicious attachment**. One download installed malware, the attackers got inside, and they deployed ransomware on critical files.

### ⛓️ How the Attack Unfolded

```mermaid
flowchart LR
    A[📧 Phishing email<br/>sent to employees] --> B[📎 Malicious attachment<br/>downloaded]
    B --> C[🦠 Malware installed]
    C --> D[🔓 Attackers gain access<br/>to the network]
    D --> E[🔒 Ransomware encrypts<br/>critical files]
    E --> F[💬 Ransom note shown]
    F --> G[🛑 Operations shut down]
    style A fill:#fff3cd,stroke:#cc9900,color:#000
    style E fill:#ffcccc,stroke:#cc0000,color:#000
    style G fill:#ffcccc,stroke:#cc0000,color:#000
```

### 🧾 The 5 W's

| | |
|---|---|
| **Who** | An organized group of unethical hackers known for targeting healthcare and transportation organizations |
| **What** | A ransomware incident: critical files, including patient records, were encrypted and a ransom was demanded |
| **When** | Tuesday at about 9:00 AM |
| **Where** | A small U.S. health care clinic (employee computers and internal files) |
| **Why** | Phishing emails gave the attackers access. The motive looks financial, because the ransom note demanded a large payment for the decryption key |

**Tools used:** none. This was an analysis and documentation exercise.

### 🔧 My Analysis: How to Prevent a Repeat

| Layer | Control |
|-------|---------|
| 👤 People | Regular **phishing awareness training** and an easy way to report suspicious emails |
| 📧 Email | Attachment scanning or sandboxing and spam filtering |
| 💻 Endpoints | Endpoint protection, patching, and limiting what users can install or run |
| 🔐 Access | **Least privilege** and network segmentation, so one infected computer can't reach everything |
| 💾 Recovery | **Offline backups**, tested regularly, so files can be restored without paying |
| 📋 Process | A written, practiced **incident response plan** |

### ❓ Should the Company Pay the Ransom?

My view: **it's best not to, and the better answer is to be ready so the question never arises.**

- Paying doesn't guarantee the files come back.
- It funds the attackers and encourages more attacks.
- Law enforcement agencies generally advise against paying.
- Good, tested backups give the company another path to recovery.

For a U.S. healthcare organization, a real decision would also involve legal counsel and its reporting obligations (such as health data breach rules), not only a technical call.

---

## 🧠 What This Taught Me

1. **Most attacks start with a person, not a firewall.** One click on one attachment was enough.
2. **Backups are the real defense against ransomware.** They turn a disaster into an inconvenience.
3. **Documentation is part of the response.** The 5 W's force you to be clear, short, and factual.

---

## 📝 Entry Template (for future incidents)

```
Date:
Entry #:
Description:
Tool(s) used:
The 5 W's:
  Who:
  What:
  Where:
  When:
  Why:
Additional notes:
```

---

## 📂 Repository Contents

```
📁 incident-handlers-journal
├── README.md                          ← entries and analysis
├── Incident-Handlers-Journal.pdf      ← the journal document (preview on GitHub)
└── Incident-Handlers-Journal.docx     ← editable version
```

---

## 👤 Author

**Mohamed Kotb**: aspiring Red Team operator & Ethical Hacker
🔗 [LinkedIn](https://www.linkedin.com/in/mohamed-kotb-a13607444) · 💻 [GitHub](https://github.com/mohamedkotb-dev)

*Built as part of the Google Cybersecurity Certificate (Coursera). The incident is a training scenario.*
