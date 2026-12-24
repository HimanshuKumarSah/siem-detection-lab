# SIEM Detection Lab — Attack Simulation & Rule Tuning

> **Status:** 🟡 **Partial — lab decommissioned.** Architecture, build documentation,
> and qualitative test results are complete (see [`docs/report.pdf`](docs/report.pdf)).
> Attack simulations, custom detection rules, and the FP tuning metric are
> **pending lab rebuild** and are tracked as unchecked items below.
>
> **Source:** VIT-AP capstone project *"Custom Firewall using Open Source Tools"* (Dec 2025)
> **Playbook:** Playbook 2 — SIEM Detection Lab: Attack Simulation & Rule Tuning

## 1. Overview

This lab pairs an OPNsense firewall with a Wazuh SIEM on a Proxmox host to detect and
alert on network attacks in real time. It proves the full detection pipeline end to end:
firewall policy logs → syslog ingestion → Wazuh correlation → custom rules → dashboard
visualization.

## 2. Architecture

```mermaid
flowchart TB
    subgraph PX["Proxmox VE host"]
        OPN["OPNsense firewall<br/>(gateway · Suricata IDS/IPS)"]
        WZ["Wazuh server<br/>(manager + indexer + dashboard)"]
        VICTIM["Linux victim VM(s)<br/>(auth.log / syslog)"]
        DASH["React + Node dashboard<br/>(Nginx reverse proxy)"]
        KALI["Kali attacker VM"]
    end
    KALI -->|"attack traffic"| OPN
    OPN -->|"syslog: firewall + Suricata events"| WAZUH_LINK
    VICTIM -->|"syslog: auth events"| WAZUH_LINK
    WAZUH_LINK["TCP/1514 syslog"] --> WZ
    WZ -->|"REST API: alerts / correlation"| DASH
    OPN -->|"API: traffic + connection table"| DASH
```

**Traffic model:** all lab traffic is forced through OPNsense. OPNsense runs Suricata
(inline IDS/IPS) and forwards firewall + IDS events over syslog to Wazuh; Linux victims
forward `/var/log/auth.log` the same way. A React/Node dashboard pulls from both the
OPNsense API and the Wazuh REST API through a Node backend (Nginx reverse proxy, HTTPS).

Full component roles, software versions, and configuration steps are documented in
[`docs/report.pdf`](docs/report.pdf) (Chapter 2 + Appendix).

## 3. Detection rules — ⬜ planned, not yet authored

No custom rules have been authored yet. The following are **designs only** (from the
playbook) and must be written, tuned, and verified against a live lab before this table
can claim anything:

| Rule ID | Name | Trigger (planned) | Level | Status |
|---------|------|-------------------|-------|--------|
| `100001` | SSH brute force | >5 failed logins from one src in 60s | 10 | ⬜ pending rebuild |
| `100002` | Compromised credential | Successful logon after failure burst | 12 | ⬜ pending rebuild |
| `100003` | Outbound beaconing | Periodic connections to same dest from one host | 8 | ⬜ pending rebuild |

See [`detections/README.md`](detections/README.md) for the rule templates.

## 4. Attack simulations — ⬜ pending

None of the five simulations have been executed against the current (rebuilt) lab.
The capstone report contains **qualitative** results only — port scans, brute-force
attempts, and simulated payloads were detected by Suricata and correlated by Wazuh,
but no per-simulation evidence or measured counts were recorded.

| # | Simulation | Planned method | Expected Wazuh signal | Status |
|---|------------|----------------|----------------------|--------|
| 1 | Port scan | `nmap -sS -p- <target>` from Kali | Firewall log flood; repeated attempts from one source | ⬜ pending |
| 2 | SSH brute force | `hydra -L users.txt -P <wordlist> ssh://<target>` | Burst of `Failed password` events | ⬜ pending |
| 3 | Failed → successful logon | Fail 20×, then succeed | Failures + success = compromise indicator | ⬜ pending |
| 4 | Policy violation | Connect to a blocked port / disable a rule | OPNsense block/allow showing policy deviation | ⬜ pending |
| 5 | Outbound beaconing (C2) | `curl` loop to an external IP every N seconds | Periodic outbound from a single host | ⬜ pending |

Writeups live in [`simulations/`](simulations/).

## 5. Dashboard

React + Node.js + Chart.js telemetry UI served behind Nginx, pulling live data from the
OPNsense and Wazuh APIs (`/traffic`, `/alerts`, `/anomalies`, `/bandwidth`).

**Dashboard homepage** (from the capstone build — Fig 6 in [`docs/report.pdf`](docs/report.pdf)):

![Custom OPNsense Firewall dashboard homepage](dashboard/screenshots/dashboard-homepage.jpg)

> *Active connections, threats blocked, anomalies detected, bandwidth usage, traffic
> overview, and bandwidth-by-app breakdown.*

**Wazuh SIEM integration tab** (from the capstone build — Fig 7 in
[`docs/report.pdf`](docs/report.pdf)):

![Wazuh SIEM integration tab — alert feed, threat distribution, alert trends](dashboard/screenshots/dashboard-wazuh-tab.jpg)

> *Alert feed with severity ratings (brute force / SQLi / port scan, each with a
> Block Source action), threat distribution, and alert-trends chart — the SIEM view
> this lab's simulations and custom rules are built to feed.*

New lab screenshots (attack + alert pairs, before/after tuning) are pending:
[`dashboard/screenshots/`](dashboard/screenshots/).

## 6. Coverage gaps / limitations

- **Lab is decommissioned** — no live verification has been performed since teardown;
  all simulation and rule statuses above are honest placeholders, not results.
- **No measured FP metric yet** — the `[X]%` false-positive reduction number has *not*
  been measured and is deliberately left blank.
- **Qualitative-only history** — the capstone report confirms detections occurred but
  records no alert counts, thresholds, or rule source.
- **No custom rules shipped** — only the Wazuh stock ruleset was in use during the
  capstone; authored rules (`100001`–`100003`) are unbuilt designs.
- **Known blind spots to document after rebuild:** encrypted traffic content,
  host-level activity on machines without agents, and detection gaps between
  firewall-log-only sources vs. agent-based telemetry.

## Roadmap

- [x] Lab built and tested (capstone, Dec 2025) — *since decommissioned*
- [x] Architecture + build documentation → [`docs/report.pdf`](docs/report.pdf)
- [ ] Rebuild lab (OPNsense + Wazuh + victim + Kali on Proxmox)
- [ ] Pre-flight verification (ingestion confirmed before any attack)
- [ ] 5 simulations + paired screenshots
- [ ] 3 custom Wazuh rules + measured FP tuning number
- [ ] Resume bullets (blocked until everything above is done)

> **Honesty rule:** resume bullets stay blank until each attack is actually executed
> and documented, and no number appears here that was not measured.
