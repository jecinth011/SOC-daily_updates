# SYSMON Configuration on Wazuh 

Notes : Even my agent is active and running ,I analyze there is a bridge that is left to connect Sysmon-log collection and Wazuh-A SIEM TOOL

## Problem

After installing Wazuh server on Ubuntu and Sysmon on my Windows , the Wazuh dashboard showed **zero alerts**, even though:

- The agent showed as **Active (1)** in the dashboard
- Sysmon events were visible in Windows Event Viewer (`Microsoft-Windows-Sysmon/Operational`)

## Investigation

**1. Agent connection errors.** The agent log (`ossec.log`) showed:

```
ERROR: (1216): Unable to connect to 'YOUR IP : 1514'/tcp': 'No connection could be made because the target machine actively refused it.'
```

Checking the end of the log showed these were old errors from the Wazuh manager still starting up. The agent connected successfully afterwards:

```powershell
Get-Content "C:\Program Files (x86)\ossec-agent\ossec.log" -Tail 20
```
 makes sure , the latest information ranging 20 content is available in ossec.agent ( WAZUH AGENT ) 

```
INFO: (4102): Connected to the server ([YOUR IP ]:1514/tcp).
INFO: Agent is now online.
```

**2. Root cause.** The agent was connected, but it was not configured to read the Sysmon event channel, so no Sysmon events reached the server.

## Fix

Open the agent config as Administrator:

```powershell
notepad "C:\Program Files (x86)\ossec-agent\ossec.conf"
```

I added  this block inside `<ossec_config>`:

```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```
-the changes were done in Notepad and make sure you put this code between <localfile> </localfile> Then save it on Notepad.

Restart the agent:

```powershell
Restart-Service -Name wazuh
```

Verifying the agent picked it up or not ! 

```powershell
Select-String -Path "C:\Program Files (x86)\ossec-agent\ossec.log" -Pattern "sysmon"
```
NOTE TO REMEMBER : sometimes the commands you enter might not be on required terminal so make sure to double check the command suited for needed terminals only 
There is difference in server commands over SSH and Commands on Windows.
## SUMMARY OF THIS CONFIGURATION

- "Active" in the dashboard only means the agent is connected. It does not mean the agent is collecting the logs you want.
- check the **newest** lines of `ossec.log`, since old errors stay in the file.
- `Select-String` and `Restart-Service` only work in **PowerShell** (prompt starts with `PS`), not Command Prompt.
- Run commands on the right machine: server commands over SSH, agent commands on Windows.
