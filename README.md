# Wazuh SIEM Lab – Failed Login Detection

I built a small Wazuh SIEM lab at home to practice SOC work. The Wazuh manager runs on an Ubuntu virtual machine and my Windows laptop is connected as an agent.

## Lab setup

- **Wazuh manager:** Wazuh 4.14.11 on Ubuntu Server 24.04 (VirtualBox VM)
- **Agent:** Wazuh agent 4.14.11 on Windows 10 Pro
- **Dashboard:** Wazuh dashboard, accessed locally
- **Agent name:** `nitin-laptop`

## What I tested

I tested failed login detection on the Windows laptop:

1. Locked the Windows laptop.
2. Entered a wrong password three times.
3. Logged in with the correct password.
4. Searched the Wazuh dashboard for Windows Event ID **4625**.

## Result

The dashboard showed three **Logon Failure – Unknown user or bad password** alerts from `nitin-laptop`, rule ID **60122**, level **5**. This confirmed that Windows Security logs were reaching the Wazuh manager and alerts were being generated correctly.

## Troubleshooting during setup

- The Windows agent installer failed because `C:\Windows\SysWOW64\msiexec.exe` was missing. I repaired it with Windows System File Checker (`sfc`) and then installed the agent successfully.
- The VM disk became full because Vulnerability Detection data used about 21 GB. I cleaned the vulnerability queues, disabled Vulnerability Detection for this small lab, restarted the manager, and verified that alerts started appearing in the dashboard.

## Screenshots

### Agent active in the Wazuh dashboard

![Agent active](screenshots/01-agent-active.jpg)

### Windows events received from the agent

![Windows events](screenshots/02-windows-events.jpg)

### Failed login alerts for Event ID 4625

![Failed login alerts](screenshots/03-failed-login-alerts-4625.jpg)

## Skills practiced

Wazuh, SIEM, SOC, log analysis, Windows Event Logs, Linux, and troubleshooting.
