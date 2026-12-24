# Detection rules

**Status:** ⬜ none authored yet — pending lab rebuild.

During the capstone, only the Wazuh **stock ruleset** was in use (tuned thresholds,
no custom-authored rules). The three rules below are *designs* from the playbook and
must be written, tuned, and verified against a live lab before any of them can be
claimed as working detections.

## Planned rules

| Rule ID | Name | Trigger (planned) | Level | Status |
|---------|------|-------------------|-------|--------|
| `100001` | SSH brute force | >5 failed logins from one src in 60s | 10 | ⬜ pending |
| `100002` | Compromised credential | Successful logon after failure burst | 12 | ⬜ pending |
| `100003` | Outbound beaconing | Periodic connections to same dest from one host | 8 | ⬜ pending |

## Rule template (NOT yet adapted — placeholder `<if_sid>`)

```xml
<!-- TEMPLATE ONLY — do not deploy as-is.
     <if_sid> must be verified against the correct parent rule for the log
     source at runtime: /var/ossec/ruleset/rules/ -->
<rule id="100001" level="10">
  <if_sid>xxxx</if_sid>
  <field name="srcip">.*</field>
  <description>SSH brute force detected from $srcip</description>
  <mitigation>Block source IP, force password reset, review auth logs</mitigation>
  <group>authentication_failed,brute_force,</group>
</rule>
```

## Required before a rule lands in this folder

1. Rule authored against real decoded events (not guesses)
2. Re-run of the attack confirms the rule fires (screenshot)
3. Benign-traffic check: rule stays quiet on normal traffic
4. FP reduction measured with the baseline/tuned formula — **never estimated**
