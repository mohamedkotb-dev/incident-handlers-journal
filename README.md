# 📓 Incident Handler's Journal

![Skill](https://img.shields.io/badge/Skill-Incident%20Documentation-blue)
![Topic](https://img.shields.io/badge/Topic-Phishing%20%C2%B7%20Malware%20%C2%B7%20IDS%20%C2%B7%20Packets-red)
![Method](https://img.shields.io/badge/Method-The%205%20W's-black)
![Type](https://img.shields.io/badge/Type-Scenario%20%26%20Lab--based-lightgrey)

> A living log of the security incidents and tools I work with while studying for the Google Cybersecurity Certificate. Each entry follows the same format, so anyone can understand what happened in under two minutes. **New entries get added as I move through the course.**

Why a journal? In incident response, **if it isn't documented, it didn't happen**. Clear notes help the team investigate, report to the right people, and learn from the incident.

---

## 📂 Entries

| # | Entry | Date | Type |
|---|-------|------|------|
| [001](#entry-001-healthcare-phishing--ransomware-incident) | Healthcare clinic: phishing leads to ransomware | Dec 27, 2026 | Ransomware |
| [002](#entry-002-financial-services-phishing--malicious-attachment-bfsvcexe) | Financial services: phishing with a malicious attachment (bfsvc.exe) | Jan 1, 2027 | Phishing / Malware |
| [003](#entry-003-suricata-ids-setup--signature-analysis) | Suricata IDS: signature analysis (lab) | Jan 1, 2027 | Tool documentation |
| [004](#entry-004-network-packet-capture--analysis-tcpdump--wireshark) | Packet capture with tcpdump / Wireshark (lab) | Jan 1, 2027 | Tool documentation |

### 🧰 Tools across the entries

| Tool | Used for | Entry |
|------|----------|-------|
| **VirusTotal** | Checking a suspicious file hash against many security vendors | 002 |
| **Phishing playbook + alert ticket** | Following triage steps and escalating | 002 |
| **Suricata** | Network IDS: matching signatures and writing EVE JSON alerts | 003 |
| **tcpdump** | Command-line packet capture | 004 |
| **Wireshark** | Filtering and inspecting packet captures | 004 |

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

## Entry 002: Financial Services Phishing & Malicious Attachment (bfsvc.exe)

### 📖 The Story

**Wednesday, July 20, 2022, 9:30 AM.** At a financial services company, an HR employee gets an email from a "job applicant" named Clyde West. It looks like a normal application: a resume and a cover letter, in one attachment.

The email has a few odd details (grammar mistakes, and a subject line with a typo in the job title), and the attachment is **password protected**, which also keeps automated email scanners from looking inside it.

The employee opens it. The file is really an **executable (`bfsvc.exe`)**. An alert fires, and it lands on my desk as a **high-severity** ticket.

### ⛓️ The Investigation

```mermaid
flowchart LR
    A[📧 Email from fake<br/>job applicant] --> B[📎 Password-protected<br/>bfsvc.exe]
    B --> C[👤 HR employee<br/>opens it]
    C --> D[🚨 Alert fires]
    D --> E[🔍 Check file hash<br/>on VirusTotal]
    E --> F[🦠 Confirmed malicious<br/>53 of 70 vendors]
    F --> G[⬆️ Ticket escalated<br/>to Level 2]
    style B fill:#ffcccc,stroke:#cc0000,color:#000
    style F fill:#ffcccc,stroke:#cc0000,color:#000
    style G fill:#fff3cd,stroke:#cc9900,color:#000
```

### 🧾 The 5 W's

| | |
|---|---|
| **Who** | An unknown attacker impersonating a job applicant ("Clyde West"). An HR employee opened and downloaded the attachment |
| **What** | A malicious, password-protected executable (`bfsvc.exe`) disguised as a resume and cover letter was downloaded onto an internal workstation |
| **When** | Wednesday, July 20, 2022, at 09:30:14 AM |
| **Where** | An employee's computer inside the financial services company's network |
| **Why** | Social engineering (a fake job application) plus password protection to get past email scanning and trick the employee into running the malware |

**Tools used:** VirusTotal (hash check: 53 of 70 vendors flagged it as malicious, linked to the flagpro/fragtor trojan family), plus the phishing playbook and alert ticket template to triage, document evidence and escalate.

### 🧭 Where this fits: NIST Incident Response Lifecycle

This work sits in the **Detection and Analysis** phase: verify the alert, gather evidence, decide severity, and hand off to the next level.

### 📌 Verdict and Escalation

Ticket status: **Escalated** to Level 2, because of the high severity, the **confirmed malicious hash**, the suspicious email (errors in the subject line and body), and the possible **credential theft or backdoor** behavior of this malware family.

---

## Entry 003: Suricata IDS Setup & Signature Analysis

### 📖 What I Did

Set up **Suricata**, a network intrusion detection system, in a Kali Linux lab and worked with custom **detection signatures**, reading the alerts in **EVE JSON** logs.

### 🔬 Anatomy of a Suricata Rule

A rule has a **header** and **options**:

```
alert http $HOME_NET any -> any any (msg:"Example: suspicious request"; flow:established,to_server; content:"example"; sid:1000001; rev:1;)
└──────────── header ────────────┘ └──────────────────────────── options ────────────────────────────┘
```
*Illustrative example of the structure, not a production rule.*

| Part | What it does |
|------|--------------|
| **Header** | Action, protocol, source and destination IPs and ports, direction |
| `msg` | The alert text you see in the log |
| `flow` | Which traffic direction and connection state to match |
| `content` | The pattern to look for in the traffic |
| `sid` / `rev` | Unique rule ID and its revision number |
| `threshold` | Limits how often an alert fires, to control alert volume |

### 🧠 Key Takeaway

**Refining a broad rule makes detection more accurate and cuts alert fatigue.** A SOC analyst who gets thousands of noisy alerts misses the real one.

---

## Entry 004: Network Packet Capture & Analysis (tcpdump / Wireshark)

### 📖 What I Did

Captured and inspected network packets to understand **TCP/IP layers**, **IPv4 headers** and protocol details.

- **tcpdump** from the command line to capture raw packets, limiting the count with `-c` (for example, `-c 5`), and reading fields like **ToS, TTL, flags and ports**.
- **Wireshark** to filter, sort and inspect packet captures (`.pcap`) for suspicious patterns.

```bash
sudo tcpdump -c 5      # capture only 5 packets (example)
```

### 🧠 Key Takeaway

Knowing what's inside a packet header (IPs, ports, protocols, checksums) makes anomalies, and even **lateral movement**, much easier to spot.

---

## 🧠 What This Taught Me

1. **Most attacks start with a person, not a firewall.** One click on one attachment was enough, twice.
2. **Backups are the real defense against ransomware.** They turn a disaster into an inconvenience.
3. **Verify before you trust.** A file hash check on VirusTotal turns a suspicion into evidence in minutes.
4. **Detection needs tuning.** A noisy rule is almost as bad as no rule.
5. **Packets don't lie.** When logs are unclear, the traffic itself shows what happened.
6. **Documentation is part of the response.** The 5 W's force you to be clear, short, and factual.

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

*Built as part of the Google Cybersecurity Certificate (Coursera). The incidents and labs are training scenarios.*
