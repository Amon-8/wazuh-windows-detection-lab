# Wazuh Windows Detection Lab

I built this home lab to follow a Windows security event from the endpoint to the Wazuh dashboard. I verified two detections: a new file in a monitored folder and a failed sign-in on a local test account.

## Lab setup

```text
Windows 11 VM                     Ubuntu Server VM
Security log + monitored folder → Wazuh agent → Wazuh manager → indexer → dashboard
```

- **Windows:** Windows 11 guest, shown in Wazuh as `WIN11-WAZUH`.
- **Monitoring:** Wazuh 4.14 all-in-one deployment on Ubuntu Server 24.04 LTS.
- **Network:** A VirtualBox host-only network carried lab traffic. Separate NAT adapters provided outbound access; no dashboard port was forwarded to the internet.

## What I tested

| Test | What I did | What I verified |
| --- | --- | --- |
| File integrity monitoring | Created a harmless text file in a folder configured for real-time monitoring. | Wazuh recorded the file as `added`: rule **554**, level **5**. |
| Windows sign-in monitoring | Intentionally entered an incorrect password for a standard local account in the Windows VM. | The Windows Security log recorded event **4625**. Wazuh classified it under rule **60122**, level **5**, and indexed the alert. |

### 1. File added to a monitored folder

I created `fim-proof-20261207.txt` under `C:\Wazuh-Lab\Integrity`. The dashboard showed the file path, the `added` action, and rule **554**.

![Wazuh file integrity alert showing an added file and rule 554](evidence/file-added.png)

### 2. Failed local Windows sign-in

I filtered the dashboard for the Windows agent and the failed-logon rule:

```text
agent.name: "WIN11-WAZUH" AND rule.id: "60122"
```

The latest matching row captured in the test was **7 Dec 2026 at 15:40:10 AEDT**. The expanded record showed **Security** as the Windows channel and **4625** as the event ID.

![Wazuh dashboard showing level-5 logon failure alerts](evidence/failed-logon-results.png)

![Expanded alert showing Windows Security event 4625](evidence/windows-event-4625.png)

[Read the triage note](docs/failed-logon-triage.md) · [Repeat the validation](docs/validation-guide.md)

## Scope

This is a defensive home lab, not a production deployment. It demonstrates event collection and alert validation, not intrusion, attribution, automated response or AI-assisted detection.
