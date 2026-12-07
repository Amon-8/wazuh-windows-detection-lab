# Validation guide

These steps assume a running Wazuh manager and an active Windows agent in a lab you control. The screenshots in this repository show the results from this build, not a full installation walkthrough.

## File integrity monitoring

1. Confirm the agent is active and that real-time file integrity monitoring is enabled for a dedicated lab folder.
2. Create a new harmless text file inside that folder. Use a fresh filename so this tests an addition, not an edit.
3. In the dashboard’s file integrity events, filter for the Windows endpoint and rule **554**. Confirm the file path and that `syscheck.event` is `added`.

## Windows sign-in monitoring

1. Use a separate standard local account in the Windows VM. Do not use a personal or work account.
2. At the VM sign-in screen, enter a wrong password once for that test account, then sign in normally.
3. In **Threat Hunting → Events**, choose a time range that includes the test and filter for your Windows agent and `data.win.system.eventID: "4625"`.
4. Expand the matching alert. Confirm the **Security** channel and the failed-logon rule. This lab matched **60122**.
5. If nothing appears, check for event **4625** in the guest’s Windows Security log first. If Windows has the event but the dashboard doesn’t, check agent connectivity, Security event collection and the dashboard time filter before repeating the test.
