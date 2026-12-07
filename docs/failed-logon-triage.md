# Triage note: failed Windows sign-in

**Disposition:** Expected test activity. No escalation for this exercise.

## Observed

- Endpoint: `WIN11-WAZUH`.
- Latest matching dashboard alert: 7 Dec 2026, 15:40:10 AEDT.
- Windows Security event **4625**; Wazuh rule **60122** (level **5**), “Logon Failure - Unknown user or bad password”.
- The indexed alert reported logon type **2**, which is an interactive sign-in.
- The dashboard displayed four matching rows around the test. That is an alert count, not a verified count of separate manual attempts.

![Wazuh classification and authentication_failed rule group](../evidence/failed-logon-rule.png)

## What I would check next

For an unexpected alert, I would compare the Windows event record IDs, timestamps, target account and logon type to check whether the rows represent distinct events. I would then look for a related successful sign-in (event **4624**) and check whether the user or service was expected to sign in at that time. These are suggested checks, not findings from this lab.

A failed sign-in alone does not establish compromise.
