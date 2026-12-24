# Simulation 04 — Policy Violation / Unauthorized Port

**Status:** ⬜ not executed (lab pending rebuild)

## Planned method

Connect to a port that OPNsense policy blocks, or temporarily disable a firewall
rule and show the resulting deviation in the logs.

## Expected signal

- OPNsense block/allow log entry showing traffic that violates intended policy
- Proves understanding of firewall policy detection, not just host logs

## Evidence (pending)

- [ ] OPNsense block/allow log entry
- [ ] Wazuh alert (if forwarded/correlated) with timestamp
- [ ] Paired screenshot: attempt + log entry, same timestamp

## Findings / tuning notes (pending)

*(what alerted → policy context → residual risk, e.g. rules disabled during an incident)*
