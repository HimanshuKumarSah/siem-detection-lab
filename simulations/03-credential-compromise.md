# Simulation 03 — Failed Logon Burst → Successful Logon

**Status:** ⬜ not executed (lab pending rebuild)

## Planned method

Fail authentication 20× against the Linux victim, then succeed with valid
credentials — simulating a compromised credential being used after a spray.

## Expected signal

- Failure burst (`Failed password`) followed by a successful login
- Failures + success from the same source = account-compromise indicator
- Target for custom rule `100002` (successful logon after failure burst, level 12)

## Evidence (pending)

- [ ] Raw auth logs (failures + the success line)
- [ ] Wazuh alert with timestamp
- [ ] Paired screenshot: attack console + Wazuh alert, same timestamp

## Findings / tuning notes (pending)

*(what alerted → FP counts before/after tuning → residual risk)*
