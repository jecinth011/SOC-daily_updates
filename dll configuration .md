# Detecting DLL Loads with Sysmon and Wazuh

A home lab that detects DLLs loaded from user-writable folders on Windows.

## Setup

- Windows endpoint with Sysmon and the Wazuh agent
- Wazuh manager on Ubuntu

**Data flow:** Sysmon (Event ID 7) → Wazuh agent → Wazuh manager → custom rule 100100 → dashboard

## Sysmon filter

```
<ImageLoad onmatch="include">
  <ImageLoaded condition="contains">\Temp\</ImageLoaded>
  <ImageLoaded condition="contains">\AppData\</ImageLoaded>
  <ImageLoaded condition="contains">\Users\Public\</ImageLoaded>
</ImageLoad>
```

## Agent configuration (ossec.conf)

```
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

## Detection rule

See [local_rules.xml](local_rules.xml).

## Test (harmless)

```powershell
Copy-Item C:\Windows\System32\version.dll "$env:TEMP\test.dll" -Force
rundll32.exe "$env:TEMP\test.dll,Test"
```

A "missing entry" popup is expected.

**Dashboard search:** `data.win.eventdata.imageLoaded: *test.dll`
<img width="677" height="82" alt="image" src="https://github.com/user-attachments/assets/a44cb296-165f-40a0-92d0-c5ebd5272cbb" />


## What an analyst should check

- `rundll32.exe` loading a DLL from a Temp folder
- File name (`test.dll`) differs from `OriginalFileName` (`VERSION.DLL`)
- Signature, hash, parent process and user

Legitimate software such as Google Updater also runs from `AppData`, so this rule can produce false positives and needs tuning.

## Problems I solved

| Problem | Fix |
|---|---|
| Wrong field capitalisation (`imageloaded`) | Changed to `imageLoaded` |
| Typos in the rule (`filed`, comma instead of dot) | Corrected the XML |
| Dashboard filter `rule.level: 15` hid results | Removed the filter |
| Archive log looked frozen | `logall_json` was off |

## What I learned

A log on the endpoint does not guarantee an alert in the SIEM. I check each stage: Sysmon, agent, manager, rule, dashboard.
