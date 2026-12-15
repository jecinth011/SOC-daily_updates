# Deep Dive into Security Logging in Windows Event Viewer

**DATE:** 12/15/2026

**Topic:** Log analysis of different security event IDs along with attack mapping analysis with the help of Windows Event Viewer.

---

## What I did today

- Investigated different **Event IDs along with their Task Category** in the Security log.
- Read the **XML view** of events (Details tab → XML View) to extract the information the friendly view hides.
- Encountered a fun experience with **Event 5379** (see the bottom section, it's the best part).

---

## Svchost

**svchost.exe (Service Host)** is a Windows-oriented process that acts as a shared container for multiple Windows services running on `.dll` files.

**Why Windows uses svchost.exe**

- **Resource Efficiency:** Instead of launching dozens of separate `.exe` processes for every background service, Windows groups related services into shared `svchost.exe` instances to save memory and CPU overhead.
- **Normal Behavior:** Seeing **many `svchost.exe` processes running simultaneously** in Task Manager or Event Viewer (Event ID 4688) is completely normal.

**What to check when hunting**

- Legit path: `C:\Windows\System32\svchost.exe`
- Legit parent: `services.exe`
- Usually runs with `-k <group>` in the command line
- Wrong path, wrong parent or lookalike names (`svch0st.exe`, `scvhost.exe`) = masquerading → **T1036.005** ( look into detail information given by security logs )

## Taskhost

Runs all the task services, for e.g. services running on `taskhostw.exe`. Same as svchost, a name attackers love to imitate.

## Notes

When you turn on command process auditing, the older processes will **not** have the command line in them, but the upcoming processes will have it!

To turn it on:
- Enable *Audit Process Creation* (Advanced Audit Policy → Detailed Tracking)
- Enable *Include command line in process creation events* (Group Policy → Administrative Templates → System → Audit Process Creation)

## Tokenization

When a user logs on, Windows builds an **access token** for that session, and every process started in that session gets a copy of it. A token holds the user SID, group SIDs, privileges, the integrity level and the logon session (this is why the **Logon ID** ties events together).

In Event 4688 you will see **Token Elevation Type**:

| Value | Type | Meaning |
|---|---|---|
| `%%1936` | Type 1 | Default/full token (no UAC split) |
| `%%1937` | Type 2 | Elevated token (ran as administrator) |
| `%%1938` | Type 3 | Limited token (standard, UAC-filtered) |

**Attack mapping:** stealing/duplicating tokens to act as someone more privileged = **T1134 (Access Token Manipulation)**.

## Windows Integrity Level

Decides what a process can write to or modify, even before normal permissions are checked. A process can't modify objects of a higher integrity level.

| Level | Typical use | SID |
|---|---|---|
| Untrusted | Very restricted processes | `S-1-16-0` |
| Low | Sandboxed apps (browser tabs) | `S-1-16-4096` |
| Medium | Normal user processes | `S-1-16-8192` |
| High | Elevated / administrator processes | `S-1-16-12288` |
| System | OS services (SYSTEM) | `S-1-16-16384` |

A **Medium** process suddenly spawning a **High/System** child is worth a look (possible privilege escalation). In 4688 look at the **Mandatory Label** field.

---

## NOTE TO REMEMBER

When an event like **5379** is created in log name **Security** and there is **no additional information** about it, then one must look into **Sysmon logs** adjacently.

**Attack mapping:** 5379 = Credential Manager credentials were read → **T1555.004**. Mostly benign, but I needed to confirm it.

For e.g. in my case of encountering **5379**, I looked into the logs with **read operation**. For me to identify whether this alert can turn into an incident or not, I checked through Sysmon.

**Take the Logon ID and the exact UTC time, even to the seconds, copy it and store it somewhere else.** PERSONALLY I RECOMMEND YOU TO OPEN NOTEPAD AND PASTE IT THERE.

And then comes the next part: opening Sysmon, which I have already tuned in my <https://github.com/jecinth011/SOC-daily_updates/blob/main/SYSMON.EXE-Configuration-Guide.md , you can check on how to configure it.

> 

Now filter the logs, then:

<img width="875" height="884" alt="image" src="https://github.com/user-attachments/assets/057823e5-bb0c-433e-911c-69bfe720f4b1" />



See the image shown above, that is **Filter Current Log**. Then you see the **LOGGED** option there, click on the drop down and then you will be greeted with:

<img width="784" height="240" alt="image" src="https://github.com/user-attachments/assets/02eea729-af51-4519-bcd3-2a352364bd4f" />

Now the noted Logon ID and UTC time will be required in this step. YOU CAN CONFIGURE THIS ACCORDING TO YOU, BUT FOR THIS ONE, we will be selecting **CUSTOM RANGE**.


<img width="781" height="325" alt="image" src="https://github.com/user-attachments/assets/7837d765-687d-469d-8a58-6212975436c2" />

Great! You have done an excellent job till now, comes the main part that we all have been waiting for!

Notice, there are **FROM, TO, FIRST EVENT, LAST EVENT**. Now these are used to customize your time frame, you can find out intervals of minutes, hours or even days. But for now, we will be using my recent one: **12/15/2026 1:01:34 PM**.

Now drop the **First Event**, then you will see **Events On**, select that.

**IF YOU SKIP THIS STEP YOU WILL NOT BE ABLE TO ACTIVATE THE DATE RANGE AND YOU WILL BE CURSING ME, MAKE SURE TO DO IT.** CHANGE THE **FIRST EVENT** TO **EVENTS ON**, THEN THE DATE RANGE WILL BE UNLOCKED!

<img width="690" height="101" alt="image" src="https://github.com/user-attachments/assets/3a3407c5-f460-4c5d-9cee-56b3391f94cd" />

>  A little attention here : the Event Viewer filter uses your system's **local time**, while Sysmon's `UtcTime` is **UTC**. Convert before you filter or you will search the wrong window.

CLICK OK, THEN AGAIN OK, OKAY!!! HAHA

Now when we see the filtered logs, don't be shocked that you see the recent ones despite filtering the logs. When you do the **Events On** option, that acts as the starting point of the recent time frame, for me it is **1:39 PM**... OR JUST SEE AT THE TOP, YOU WILL SEE THE CHANGE.

<img width="708" height="73" alt="image" src="https://github.com/user-attachments/assets/163a74f5-8906-4651-9d8c-cbe3e1e36c6c" />

Look for the time in the Date and Time column, then voila, you will find it. Just **double click**, and you will find more information about the logs that the Security log couldn't show.


If the **LogonId** matches the one you noted, you found the process behind the 5379.

**INTERESTING AND TIME CONSUMING, A SILLY TRICK TO DO A SMART JOB IN YOUR SOC JOURNEY** 😄

---

## Quick reference: ATT&CK mapping

| Technique | ID |
|---|---|
| Masquerading: Match Legitimate Name or Location | T1036.005 |
| Access Token Manipulation | T1134 |
| Credentials from Password Stores: Windows Credential Manager | T1555.004 |
