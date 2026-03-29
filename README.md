# 🚨 Threat Detection & Incident Response Lab
### TryHackMe — SOC Level 1 Analyst Path

> Completed the full **SOC Level 1 Analyst Path** on TryHackMe.  
> Detected, analyzed, and responded to **30+ simulated real-world attacks**  
> using **Splunk SIEM**, log analysis, alert triage, and incident escalation workflows.

![TryHackMe](https://img.shields.io/badge/Platform-TryHackMe-red?style=flat-square)
![Splunk](https://img.shields.io/badge/SIEM-Splunk-black?style=flat-square)
![SOC](https://img.shields.io/badge/Role-SOC%20L1%20Analyst-blue?style=flat-square)
![Status](https://img.shields.io/badge/Status-Completed-green?style=flat-square)

---

## 👤 About This Project

| Detail | Info |
|--------|------|
| **Platform** | TryHackMe |
| **Path** | SOC Level 1 Analyst |
| **Role Simulated** | SOC L1 Analyst |
| **SIEM Used** | Splunk |
| **Attacks Analyzed** | 30+ simulated scenarios |
| **Skills Covered** | Log Analysis, Alert Triage, Incident Response, Threat Intel |

---

## 🧠 What is a SOC L1 Analyst? — Simply

```
A company has hundreds of computers.
Every second → thousands of events happen.

SOC L1 Analyst job:
→ Watch the SIEM dashboard all day
→ Read security alerts
→ Decide: Is this a real attack or a false alarm?
→ If real → escalate to senior analyst
→ Write an incident report
```

> Think of it like a **security guard
> watching 100 CCTV cameras at once.**
> Something moves → you check → real threat or cat?

---

## 🗂️ Full Path Coverage

---

## MODULE 1 — Cyber Defence Frameworks

### What I Learned

```
Before detecting attacks, you need to understand
HOW attackers think and operate.
```

### MITRE ATT&CK Framework

```
ATT&CK = Adversarial Tactics, Techniques & Common Knowledge

It is a big map of everything attackers do:

TACTICS (the WHY):          TECHNIQUES (the HOW):
→ Reconnaissance            → Port scanning
→ Initial Access            → Phishing email
→ Execution                 → Running malware
→ Persistence               → Adding startup entry
→ Privilege Escalation      → Sudo abuse
→ Defense Evasion           → Deleting logs
→ Exfiltration              → Sending data out
```

> When you see an alert, you map it to ATT&CK.
> This tells you what stage the attacker is at.

### Cyber Kill Chain

```
Step 1: Reconnaissance    → Attacker researches target
Step 2: Weaponization     → Attacker builds the malware
Step 3: Delivery          → Email with malicious link sent
Step 4: Exploitation      → Victim clicks → malware runs
Step 5: Installation      → Malware installs itself
Step 6: C2 (Command)      → Attacker controls the machine
Step 7: Actions           → Data stolen / damage done
```

> As SOC analyst, your goal is to
> **stop the attacker as early as possible**
> in this chain.

### Pyramid of Pain

```
Hash Values      → Easiest for attacker to change
IP Addresses     → Easy to change
Domain Names     → Slightly harder
Network Artifacts → Harder
Tools            → Hard
TTPs             → HARDEST to change ← best to detect
```

> Detecting TTPs (how they attack) hurts attacker the most.

---

## MODULE 2 — Cyber Threat Intelligence (CTI)

### What is Threat Intelligence?

```
Before a robbery:
Police gets a tip — "3 men, black car, targeting banks"

That tip = Threat Intelligence

In cybersecurity:
"This IP is known to send phishing emails"
"This malware family targets healthcare"
"This group uses RDP brute force in South Asia"
```

### Tools Practiced

| Tool | What It Does |
|------|-------------|
| **VirusTotal** | Check if file/IP/URL is malicious |
| **AbuseIPDB** | Check if IP is reported as attacker |
| **AlienVault OTX** | Global threat sharing database |
| **MISP** | Share threat intel between organizations |
| **Shodan** | Find internet-exposed devices |

### IOC vs TTP

```
IOC = Indicator of Compromise
      (evidence an attack happened)

Examples of IOCs:
→ Suspicious IP address
→ Malicious file hash
→ Phishing domain name
→ Unusual outbound connection

TTP = Tactics, Techniques, Procedures
      (how the attacker operates)

Examples of TTPs:
→ Always attacks on weekends
→ Uses Mimikatz for credential dumping
→ Targets port 3389 (RDP) first
```

---

## MODULE 3 — Network Security & Traffic Analysis

### What I Learned

```
Every packet of data that moves on a network
leaves a trace.

As SOC analyst, you read those traces
to find attacks hiding in normal traffic.
```

### Wireshark — Network Packet Analysis

```
Wireshark captures every packet:

→ Who sent it?        (Source IP)
→ Who received it?    (Destination IP)
→ What protocol?      (HTTP, DNS, FTP, SSH)
→ What was inside?    (Payload data)
```

### Scenarios Analyzed

**Scenario 1 — Data Exfiltration via DNS**
```
Normal DNS:
Computer asks: "What is the IP of google.com?"
DNS answers: "142.250.190.46"

Hacker's DNS exfiltration:
Computer asks: "What is secretpassword123.evil.com?"
That 'subdomain' IS the stolen data!
Hacker reads it from DNS logs.

How I detected it:
→ Unusually long DNS queries
→ High volume of DNS requests
→ Unknown external domain
```

**Scenario 2 — Port Scan Detection**
```
Attacker scanned all 65,535 ports in 2 minutes.

Signs in traffic:
→ SYN packets to hundreds of ports
→ No full TCP handshake
→ Same source IP, many destinations

Identified as: Nmap SYN scan (T1046)
```

**Scenario 3 — C2 (Command & Control) Traffic**
```
Malware on victim machine calls home every 60 seconds.
This is called "beaconing."

Signs:
→ Regular intervals (exactly every 60s)
→ Same destination IP
→ Small packet size
→ Odd hours (2am, 3am)

Identified as: C2 beaconing behavior
```

### Key Protocols Learned

```
HTTP/HTTPS  → Web traffic
DNS         → Domain name lookups (common for C2)
FTP         → File transfers (often data exfiltration)
SSH         → Remote access (check for brute force)
RDP         → Remote desktop (check for brute force)
SMB         → File sharing (EternalBlue attacks)
ICMP        → Ping (used for data tunneling)
```

---

## MODULE 4 — Endpoint Security & Log Analysis

### What Are Endpoint Logs?

```
Every computer keeps a diary of everything that happens.

Windows calls it: Event Logs
Linux calls it:   Syslog / Auth.log / Audit.log

SOC analyst reads these diaries
to find suspicious activity.
```

### Windows Event IDs — Most Important

| Event ID | What It Means | Why It Matters |
|----------|--------------|----------------|
| **4624** | Successful Login | Track who logged in |
| **4625** | Failed Login | Brute force detection |
| **4648** | Login with explicit credentials | Pass-the-hash attack |
| **4672** | Admin privileges assigned | Privilege escalation |
| **4688** | New process created | Malware execution |
| **4698** | Scheduled task created | Persistence mechanism |
| **4720** | New user account created | Backdoor account |
| **4732** | User added to admin group | Privilege abuse |
| **7045** | New service installed | Malware persistence |

### Linux Log Files

```
/var/log/auth.log      → All login attempts (SSH, sudo)
/var/log/syslog        → General system events
/var/log/apache2/      → Web server access logs
/var/log/kern.log      → Kernel level events
/var/log/cron.log      → Scheduled tasks
/var/log/audit/        → Detailed audit trail
```

### Sysmon — Windows Enhanced Logging

```
Normal Windows logs miss a lot.
Sysmon fills the gaps:

Event 1  → Process created (what program ran?)
Event 3  → Network connection (where did it connect?)
Event 7  → DLL loaded (what library was used?)
Event 11 → File created (what file was dropped?)
Event 12 → Registry key created (persistence?)
Event 22 → DNS query (what domain was looked up?)
```

---

## MODULE 5 — Splunk SIEM

### What is Splunk?

```
Splunk = the CCTV control room for your network

Collects logs from:
→ Windows endpoints
→ Linux servers
→ Firewalls
→ Web servers
→ Applications

Puts them all in ONE place.
You search and analyze from one dashboard.
```

### Splunk Search Language (SPL) — Used in Lab

```splunk
-- Find all failed logins
index=windows EventCode=4625
| stats count by src_ip, user
| sort -count

-- Find brute force (10+ failures from same IP)
index=windows EventCode=4625
| stats count by src_ip
| where count > 10

-- Find successful login AFTER many failures (compromise!)
index=windows EventCode=4625 OR EventCode=4624
| stats count(eval(EventCode=4625)) as failures,
         count(eval(EventCode=4624)) as successes by src_ip
| where failures > 5 AND successes > 0

-- Find suspicious processes
index=windows EventCode=4688
| search ParentImage="*cmd.exe*" OR ParentImage="*powershell*"
| table _time, ComputerName, User, NewProcessName, CommandLine

-- Find large data transfers (exfiltration)
index=network
| stats sum(bytes_out) as total_bytes by dest_ip
| where total_bytes > 100000000
| sort -total_bytes
```

### Splunk Dashboard Panels Used

```
Panel 1: Alert Volume Over Time      → spike = attack happening
Panel 2: Top Source IPs              → who is attacking most?
Panel 3: Top Destination Ports       → what services targeted?
Panel 4: Failed vs Successful Logins → compromise indicator
Panel 5: Geographic Map of IPs       → where attacks come from
Panel 6: Process Execution Tree      → malware behavior
```

---

## MODULE 6 — 30+ Attack Scenarios Analyzed

---

### Scenario 1 — Phishing Email Attack

```
ALERT: Suspicious email with attachment detected

My Investigation Steps:
1. Checked sender domain → spoofed domain (paypa1.com vs paypal.com)
2. Checked attachment hash on VirusTotal → MALICIOUS ✅
3. Checked if any user opened it → YES, 1 user opened
4. Checked what happened after opening → PowerShell spawned
5. Checked PowerShell command → downloaded malware from URL
6. Blocked the URL + isolated the machine

MITRE Mapping:
T1566.001 → Phishing with malicious attachment
T1059.001 → PowerShell execution

Severity: HIGH
Action:   Escalated to L2 + Isolated endpoint
```

---

### Scenario 2 — Brute Force + Account Compromise

```
ALERT: 847 failed SSH logins from 45.33.32.156

My Investigation Steps:
1. Confirmed brute force → 847 failures in 4 minutes
2. Checked if any success → YES! 1 successful login
3. Checked what attacker did after login:
   → ran: whoami, id, uname -a (reconnaissance)
   → ran: cat /etc/passwd (user enumeration)
   → created new user: backdoor_user
4. Blocked IP + disabled compromised account
5. Checked if backdoor_user used anywhere else

MITRE Mapping:
T1110.001 → Brute Force: Password Guessing
T1078     → Valid Accounts (after compromise)
T1136     → Create Account (backdoor)

Severity: CRITICAL
Action:   Escalated immediately + Password reset all users
```

---

### Scenario 3 — Ransomware Detection

```
ALERT: Mass file modification detected on file server

My Investigation Steps:
1. Checked file extensions → .locked, .encrypted added to ALL files
2. Checked which process did it → svchost32.exe (fake svchost!)
3. Checked when it started → 3:47 AM (after hours)
4. Checked how it got in → RDP login from unknown IP at 3:44 AM
5. Traced back → RDP brute force 2 hours earlier

Timeline:
01:30 AM → Brute force RDP starts
03:44 AM → Correct password found, attacker logs in
03:45 AM → Malware dropped and executed
03:47 AM → File encryption begins
03:52 AM → ALERT fires in Splunk
03:55 AM → I analyzed and escalated

MITRE Mapping:
T1486 → Data Encrypted for Impact (Ransomware)
T1078 → Valid Accounts
T1490 → Inhibit System Recovery

Severity: CRITICAL
Action:   Escalated + Network isolation + IR team called
```

---

### Scenario 4 — Insider Threat

```
ALERT: Employee accessing files outside working hours

My Investigation Steps:
1. Checked time → 2:30 AM, 3:15 AM, 4:00 AM
2. Checked location → login from different country IP
3. Checked what files accessed → HR salary database
4. Checked volume → 500 files downloaded in 30 minutes
5. Compared with normal behavior → usually accesses 5-10 files

Verdict: Either account compromised OR insider threat

MITRE Mapping:
T1078 → Valid Accounts
T1213 → Data from Information Repositories
T1048 → Exfiltration Over Alternative Protocol

Severity: HIGH
Action:   Account suspended + HR notified + Investigation started
```

---

### Scenario 5 — Malware C2 Communication

```
ALERT: Repeated outbound connections to suspicious IP

My Investigation Steps:
1. Checked destination IP → 185.234.219.XX (known C2 server)
2. Checked timing → every 60 seconds exactly (beaconing)
3. Checked which process → chrome.exe (malware hiding as Chrome)
4. Checked file location → C:\Users\Public\chrome.exe (wrong location!)
5. Real Chrome is at: C:\Program Files\Google\Chrome\
   Fake Chrome is at: C:\Users\Public\ ← RED FLAG

MITRE Mapping:
T1071 → Application Layer Protocol (C2)
T1036 → Masquerading (fake chrome.exe)
T1543 → Create/Modify System Process

Severity: HIGH
Action:   Isolated machine + Blocked C2 IP in firewall
```

---

## MODULE 7 — Alert Triage Process

### What is Alert Triage?

```
50 alerts come in one day.
You cannot investigate all 50 equally.

Triage = decide which ones are:
→ Real attack (investigate NOW)
→ False positive (ignore, mark as benign)
→ Low priority (investigate later)
```

### Triage Decision Flow

```
Alert comes in
      ↓
Is the source IP known malicious?
      YES → High priority, investigate now
      NO  ↓
Is the behavior normal for this user/system?
      NO  → Investigate
      YES → Likely false positive
          ↓
Is it happening at unusual time?
      YES → Suspicious, investigate
      NO  ↓
Is the volume/frequency unusual?
      YES → Suspicious
      NO  → Probably false positive
```

### True Positive vs False Positive

```
TRUE POSITIVE  = Real attack, alert was correct ✅
                 Example: Hacker actually brute-forced login

FALSE POSITIVE = Not an attack, alert was wrong ❌
                 Example: Employee forgot password 5 times
                          → looks like brute force but isn't

TRUE NEGATIVE  = No attack, no alert ✅ (good)
FALSE NEGATIVE = Real attack, NO alert fired 😱 (dangerous)
```

---

## MODULE 8 — Incident Escalation Process

### SOC Escalation Levels

```
L1 Analyst (Me)
→ First to see the alert
→ Basic triage
→ If confirmed threat → escalate to L2

L2 Analyst
→ Deeper investigation
→ Malware analysis
→ If critical → escalate to L3

L3 / Incident Response Team
→ Full investigation
→ Forensics
→ Containment and recovery
```

### When to Escalate Immediately

```
🔴 ESCALATE RIGHT NOW if:
→ Ransomware detected
→ Data exfiltration happening now
→ Critical server compromised
→ Admin account hijacked
→ Lateral movement detected (attacker moving to other machines)
→ Active attack in progress

🟡 ESCALATE SOON if:
→ Brute force with successful login
→ New admin account created unexpectedly
→ Malware detected on endpoint
→ Suspicious scheduled task created

🟢 LOG AND MONITOR if:
→ Failed logins (no success)
→ Port scan (no follow-up attack)
→ Single phishing email (not opened)
```

### Incident Report Format

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INCIDENT REPORT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Ticket ID   : INC-2026-0042
Date        : 29 March 2026
Severity    : HIGH
Status      : ESCALATED TO L2
Analyst     : [Your Name] — SOC L1

SUMMARY:
SSH brute force from 45.33.32.156
with 1 successful login detected.
Backdoor account created post-compromise.

TIMELINE:
02:14 AM → Brute force started
02:18 AM → Successful login (root)
02:19 AM → Recon commands run
02:21 AM → Backdoor user created
02:23 AM → Alert fired in Splunk
02:25 AM → Triaged and escalated

IOCs:
Source IP    : 45.33.32.156
Username     : root
Backdoor user: sys_update99
Tool used    : Hydra (detected in logs)

MITRE:
T1110.001 → Brute Force
T1136.001 → Create Local Account

ACTIONS TAKEN:
✅ IP blocked at firewall
✅ root account locked
✅ Backdoor account deleted
✅ Escalated to L2 analyst
✅ All other admin accounts audited
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## 📊 Skills Gained — Summary

| Skill | Tools Used | Level |
|-------|-----------|-------|
| SIEM Analysis | Splunk | ✅ Hands-on |
| Log Analysis | Windows Events, Syslog | ✅ Hands-on |
| Network Traffic Analysis | Wireshark | ✅ Hands-on |
| Threat Intelligence | VirusTotal, AbuseIPDB | ✅ Hands-on |
| Alert Triage | Splunk Dashboards | ✅ Hands-on |
| Incident Reporting | Manual Documentation | ✅ Hands-on |
| MITRE ATT&CK Mapping | ATT&CK Navigator | ✅ Hands-on |
| Phishing Analysis | Email Header Analysis | ✅ Hands-on |

---

## 📁 Repository Structure

```
thm-soc-l1-lab/
│
├── 01-frameworks/
│   ├── mitre-attack-notes.md
│   └── cyber-killchain.md
│
├── 02-threat-intelligence/
│   ├── ioc-types.md
│   └── tools-used.md
│
├── 03-network-analysis/
│   ├── wireshark-filters.md
│   └── c2-beaconing-detection.md
│
├── 04-log-analysis/
│   ├── windows-event-ids.md
│   ├── linux-log-locations.md
│   └── sysmon-events.md
│
├── 05-splunk/
│   ├── spl-queries.md
│   └── dashboard-panels.md
│
├── 06-attack-scenarios/
│   ├── phishing-analysis.md
│   ├── brute-force-scenario.md
│   ├── ransomware-detection.md
│   ├── insider-threat.md
│   └── c2-communication.md
│
├── 07-incident-reports/
│   ├── INC-2026-001.md
│   ├── INC-2026-002.md
│   └── template.md
│
└── README.md
```

---

## 🎤 How to Explain in Interview

> *"I completed TryHackMe's SOC Level 1 Analyst Path,
> where I analyzed 30+ simulated attack scenarios
> using Splunk SIEM dashboards.
> I practiced the full SOC workflow —
> from receiving an alert, triaging it,
> investigating logs, mapping to MITRE ATT&CK,
> and writing incident reports.
> I handled scenarios like ransomware, phishing,
> brute force, insider threats, and C2 communication."*

---

## ⚠️ Disclaimer

> All scenarios were simulated inside TryHackMe's
> controlled lab environment.
> No real systems were targeted or affected.

---

*TryHackMe — SOC Level 1 Analyst Path | Splunk SIEM | 2025–26*
