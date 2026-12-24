# Simulation 02 — SSH Brute Force / Credential Stuffing

**Status:** ⬜ not executed (lab pending rebuild)

## Planned method

From the Kali attacker VM against the Linux victim:

```bash
hydra -L users.txt -P <wordlist> ssh://<target-ip>
```

## Expected signal

- Burst of failed auth events (`Failed password` in `/var/log/auth.log`)
- Consolidated alerts via Wazuh event correlation
- Target for custom rule `100001` (>5 failed logins from one src in 60s)

## Evidence (pending)

- [ ] Raw auth logs
- [ ] Wazuh alert with timestamp
- [ ] Paired screenshot: attack console + Wazuh alert, same timestamp

## Findings / tuning notes (pending)

*(what alerted → FP counts before/after tuning → residual risk)*
