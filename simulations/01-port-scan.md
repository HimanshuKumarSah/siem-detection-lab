# Simulation 01 — Port Scan

**Status:** ⬜ not executed (lab pending rebuild)

## Planned method

From the Kali attacker VM:

```bash
nmap -sS -p- <target-ip>
```

All traffic must pass through OPNsense (Suricata IDS/IPS inline).

## Expected signal

- Firewall log flood in OPNsense; repeated connection attempts from a single source
- Suricata alert forwarded via syslog to Wazuh, categorized with severity

## Evidence (pending)

- [ ] Raw firewall / Suricata logs
- [ ] Wazuh alert with timestamp
- [ ] Paired screenshot: attack console + Wazuh alert, same timestamp

## Findings / tuning notes (pending)

*(what alerted → how the rule was tuned → residual risk — to be filled after execution)*
