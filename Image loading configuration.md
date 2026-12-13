# Enabling Sysmon Image Load (Event ID 7) for Wazuh

**Lab:** Windows laptop with Sysmon, monitored by a Wazuh server on Ubuntu
**Date:** December 13, 2026
**Level:** Beginner, written from my own hands-on notes

## Why I did this

While investigating a Wazuh alert, I was asked to find the **hash** and **signed** information for a file. I searched the event JSON and found neither. After some reading I learned that these fields mostly come from Sysmon **image load events (Event ID 7)**, and my Sysmon config had image loading turned off.

## What I found first

My first attempt failed because I assumed Sysmon lived in `C:\Sysmon`:

```powershell
cd C:\Sysmon
# cd : Cannot find path 'C:\Sysmon' because it does not exist.
```

**Lesson:** Sysmon installs its service from `C:\Windows`, and the config file can be anywhere. Don't assume the folder, ask Sysmon.

## Step 1: Check the current Sysmon configuration

Run PowerShell **as Administrator**:

```powershell
sysmon.exe -c
```

What it showed:

- Sysmon service running
- Config file: `C:\Users\<username>\Downloads\sysmon-net.xml` (schema 4.90)
- Hashing algorithm: SHA256
- Network connection: enabled
- DNS lookup: enabled
- **Image loading: disabled**
- Rules present: ProcessCreate, NetworkConnect, FileCreate, DnsQuery

This told me which file to edit, and confirmed why I had no image load data.

## Step 2: Back up the config

```powershell
Copy-Item C:\Users\<username>\Downloads\sysmon-net.xml C:\Users\<username>\Downloads\sysmon-net-backup.xml
```

Applying a config **replaces the whole configuration**, so I edited my existing file instead of making a new one with only ImageLoad.

## Step 3: Add the ImageLoad rule

```powershell
notepad C:\Users\<username>\Downloads\sysmon-net.xml
```

Inside `<EventFiltering>`, next to the other `<RuleGroup>` blocks, I added:

```xml
<RuleGroup name="" groupRelation="or">
  <ImageLoad onmatch="include">
    <ImageLoaded condition="contains">\Temp\</ImageLoaded>
    <ImageLoaded condition="contains">\AppData\</ImageLoaded>
    <ImageLoaded condition="contains">\Users\Public\</ImageLoaded>
  </ImageLoad>
</RuleGroup>
```

I only include user-writable folders (the "unsecured" paths I had been studying) so Wazuh is not flooded with every DLL load on the system.

## Step 4: Apply the config

```powershell
sysmon.exe -c C:\Users\<username>\Downloads\sysmon-net.xml
```

## Step 5: Verify

```powershell
sysmon.exe -c
```

Result:

- **Image loading: enabled**
- `ImageLoad onmatch: include`, combined with `Or`
- Filters shown: `\Temp\`, `\AppData\`, `\Users\Public\`
- Sysmon is running

## Step 6: Confirm Event ID 7 is logged

```powershell
Get-WinEvent -FilterHashtable @{LogName='Microsoft-Windows-Sysmon/Operational'; Id=7} -MaxEvents 5
```

My first check returned:

```
Get-WinEvent : No events were found that match the specified selection criteria.
```

This was **not a setup error**. The rule only logs DLLs loaded from `\Temp\`, `\AppData\` or `\Users\Public\`, and nothing had loaded from those folders since I applied the config.

To trigger a test event safely, I copy a harmless Windows DLL into Temp and load it:

```powershell
Copy-Item C:\Windows\System32\version.dll $env:TEMP\test.dll
rundll32.exe $env:TEMP\test.dll,Test
```

A popup about a missing entry point is normal. Then I run the `Get-WinEvent` command again and look for `ImageLoaded` ending in `\Temp\test.dll`, along with the hash and signature fields. Clean up afterward:

```powershell
Remove-Item $env:TEMP\test.dll
```

**Result of the test:** *(add what you see here)*

## Step 7: Confirm the events reach Wazuh

*To be added after testing.*

## Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| `Cannot find path 'C:\Sysmon'` | Assumed the wrong folder | Run `sysmon.exe -c` and read the `Config file` line |
| `No events were found` for Event ID 7 | Nothing loaded a DLL from the filtered folders yet | Load a harmless test DLL from Temp (Step 6) and check again |
| No hash or signature in an alert | Image load disabled, or the event was file creation (ID 11) | Enable ImageLoad, or hash the file with `Get-FileHash` |

## What I learned

- Sysmon only logs what its config tells it to, and Wazuh only sees what Sysmon logs.
- `sysmon.exe -c` shows the exact config file path and what is enabled.
- Always back up the config, because applying a file replaces everything.
- Filter image loads to risky folders instead of logging everything.
- Missing evidence in an alert is not always a mistake. It can be a logging gap, and then I write "Not provided" in my notes.
