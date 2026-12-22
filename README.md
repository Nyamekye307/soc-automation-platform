# Autonomous SOC Automation Platform

A home-lab Security Operations Center (SOC) pipeline built on **Splunk** and **Python** that detects simulated attacks mapped to **MITRE ATT&CK**, correlates related alerts, scores their risk, and sends notifications, so an analyst only spends time on what matters.

**Timeline:** March 2026 - June 2026
**Tools:** Splunk (SIEM), SPL, Python, Splunk REST API, Docker, Atomic Red Team, MITRE ATT&CK

> This repository is a write-up of the project: what I built, how it worked, and what I learned. Detection queries in `/detections` are reconstructed from memory to show the logic of each detection.

---

## Results

| Metric | Result |
|---|---|
| Events analyzed | ~13,900 |
| Simulated attacks detected | 10 of 10 (100%) |
| ATT&CK-mapped detections | 4 |
| Alert noise reduced (via correlation) | 39% |
| Case decisions automated | 64% |
| False escalations | 0 |

---

## Architecture

```mermaid
flowchart LR
    A[Windows event logs<br/>VM + practice dataset] --> B[Splunk in Docker]
    R[Atomic Red Team<br/>attack simulations] --> A
    B --> C[4 SPL detections<br/>mapped to ATT&CK]
    C --> D[Python service<br/>pulls alerts via REST API]
    D --> E[Correlation engine<br/>groups related alerts]
    E --> F[Risk scoring]
    F --> G[Notifications<br/>to analyst]
```

1. **Data sources:** Windows event logs from my own virtual machine, plus a practice dataset, ingested into Splunk.
2. **Attack simulation:** I used **Atomic Red Team** to run MITRE ATT&CK techniques on the VM, producing realistic attack activity in the logs.
3. **Detection:** SPL searches in Splunk look for attacker behavior and raise alerts.
4. **Automation (Python):** a Python service
   - pulls new alerts from Splunk through the **REST API**
   - **correlates** related alerts (for example, several alerts from the same host and user in a short window) into a single case
   - assigns each case a **risk score**
   - sends **notifications** so the analyst sees the highest-risk cases first
5. **Docker:** Splunk runs in a Docker container so the lab is easy to rebuild.

---

## Detections

| # | Detection | ATT&CK technique | Windows events |
|---|---|---|---|
| 1 | Brute-force login: many failed logins followed by a success | T1110 - Brute Force | 4625 -> 4624 |
| 2 | Suspicious / encoded PowerShell execution | T1059.001 - PowerShell | 4104 (Script Block Logging) |
| 3 | *Additional detection* | - | - |
| 4 | *Additional detection* | - | - |

See [`/detections`](detections/) for the query logic of detections 1 and 2.

---

## What I learned

- **Detection is only half the job.** Raw alerts created too much noise; grouping related alerts into cases cut alert volume by 39% and made triage much faster.
- **Map everything to ATT&CK.** Tying each detection to a technique made it clear what the lab could and couldn't see.
- **Simulate, then verify.** Running Atomic Red Team tests and checking that each one fired a detection was the best way to prove the detections actually worked.
- **Automation needs guardrails.** Risk scoring let routine cases be handled automatically while anything risky still went to a human, with zero false escalations.

## Next steps

- Add more detections (persistence, privilege escalation, log clearing)
- Build a Splunk dashboard for case trends
- Containerize the Python service alongside Splunk

---

**Author:** Roselyn Nyamekye Osei · [LinkedIn](https://www.linkedin.com/in/roselyn-nyamekye-osei-6027b3432)
