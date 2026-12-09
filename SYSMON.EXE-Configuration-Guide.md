# INTRODUCTION TO SYSMON :

SYSMON also known as System Monitoring is a passive Window optional feature tool that consists of collections of processes , network connections , image loading , dns and so on . Generally there are few things that a sysmon log can give us and they are:

- **a) Event ID**
- **b) Task Category** . This is one of the crucial info that will separate each events . For eg : event 3 is for network connection - while event 3 executes ,event 1 is also created as this is new process , DNS - Event 22 and so on

---

In my Window Event Viewer , it was unfortunate that i didn't have SYSMON file which is further assessment for any malicious activities that happens in Windows.

> **Hint :** if you want to make sure SYSMON is present or not , GUI : APPLICATION AND SECURITY > MICROSOFT >WINDOWS > SYSMON > OPERATIONAL

BUT if you are unlucky like me , you need to install SYSMON by using Window's terminal . For my installation , i use window powershell.

**I WILL BREAK DOWN TO STEPS THAT I ENCOUNTERED SO READ WITH CAUTION**

---

## STEP 1 )
Search for Windows PowerShell and select it as Run as administer to gain more priveliges.

## STEP 2)
I use
```powershell
Enable-WindowsOptionalFeature -Online -FeatureName -Sysmon
```
which tells Sysmon feature to be enabled.

## STEP 3)
Then run
```powershell
sysmon.exe -i
```
, the output : sysmon installed then it started sysmon driver along with sysmon

## STEP 4)
Followed by
```powershell
sysmon.exe -c
```
to access more internal process information . From here , i was greeted by an issue. My network connection was disabled with image loading ( i skiped this enabling cause for now )

## STEP-5)
My sysmon was installed but there were no rules found . SO BROKEN INSTALLATION !

I RELIAZED I HAVE INSTALLED SYSMON BUT NOT CONFIGURED IT ! SO ONTO THE CONFIGURATION PART ( IN THE LIST THERE WERE EVENT ID 1 AND EVENT ID 5 EVEN THOUGH I USE
```powershell
curl.exe https://example.com
Get-WinEvent -FilterHashtable @{LogName='Microsoft-Windows-Sysmon/Operational'; Id=3} -MaxEvents 5
```
( key=value pairs for list of max 5 events of  EVENTID 3 .

## STEP-6)
I went into the internal directory of windows so i can add xml file to SYSMON using
```powershell
dir C:\Users\YOURUSERNAME\PWD\sysmon*
```
( pwd : just add your path in place )

## STEP-7)
```powershell
@'
<Sysmon schemaversion="4.90">
  <HashAlgorithms>SHA256</HashAlgorithms>
  <EventFiltering>
    <ProcessCreate onmatch="exclude"/>
    <NetworkConnect onmatch="exclude"/>
    <DnsQuery onmatch="exclude"/>
    <FileCreate onmatch="exclude"/>
  </EventFiltering>
</Sysmon>
'@ | Set-Content -Path C:\Users\USERNAME\pwd\sysmon-net.xml -Encoding ASCII
```
-----> ADD HERE STRINGS TO YOUR XML FILES

## STEP-8)
```powershell
dir C:\Users\USERNAME\pwd\sysmon-net.xml
```
##STEP-9)

```sysmon -c C:\Users\USERNAME\pwd\sysmon-net.xml```

## STEP-10)
confirm the status has been updated or not:
```powershell
sysmon -c
```

**THEN I SAW A CHANGE IN THE ACTUAL CODE , my NETWORK CONNECTION WAS WORKING AND EVENT 3 WAS LISTED IN THE SYSMON LOG COLLECTION......**
## Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| `Sysmon64.exe` is not recognized | My file is `Sysmon.exe`, not `Sysmon64.exe` | Used `sysmon.exe` |
| `Failed to initialize XML reader` | The XML file didn't exist yet | Created it with `Set-Content`, then ran `sysmon -c <file>` |
| Only Event IDs 1 and 5 | No configuration was loaded ("No rules installed") | Applied `sysmon-net.xml` |


