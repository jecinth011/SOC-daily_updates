# SOC Daily Updates

A running log of what I've been building and learning in my home SOC lab—setup notes, mistakes I ran into, and hands-on log triage with Wazuh, Sysmon, and Kali.

## Lab Setup
- **Host:** Windows laptop (VirtualBox)
- **SIEM:** Wazuh 4.14 all-in-one on Ubuntu Server (NAT + host-only `192.168.56.x`, SSH forwarded on port `2222`)
- **Endpoints / Attack VM:** Windows host with Sysmon (SHA256) and Kali Linux (forwarding logs with rsyslog over TCP `514`)

---

## Syllabus: Quick overview of the things that i have done ( will be updated as i commit more so ~ not final readme.md)

### 1. Lab Setup & Networking
-  SOC Daily Updates

A running log of what I've been building and learning in my home SOC lab—setup notes, mistakes I ran into, and hands-on log triage with Wazuh, Sysmon, and Kali.

## Lab Setup
- **Host:** Windows laptop (VirtualBox)
- **SIEM:** Wazuh 4.14 all-in-one on Ubuntu Server (NAT + host-only `192.168.56.x`, SSH forwarded on port `2222`)
- **Endpoints / Attack VM:** Windows host with Sysmon (SHA256) and Kali Linux (forwarding logs with rsyslog over TCP `514`)

---

## Syllabus: What's Inside

### 1. Lab Setup & Networking
- `[01-setup.md][https://github.com/jecinth011/SOC-daily_updates/blob/main/01setup.md]` — Creating the VM, installing Ubuntu Server, extending the root volume (29 GB → 57 GB), and installing Wazuh 4.14 all-in-one.
- `[02-networking.md][https://github.com/jecinth011/SOC-daily_updates/blob/main/02.%20networking.md]` — Bridged vs. NAT vs. Host-only adapters, SSH port forwarding (`2222` → `22`), and captive-portal Wi-Fi issues.
- `[03-troubleshooting.md][https://github.com/jecinth011/SOC-daily_updates/blob/main/troubleshooting_wazuh-home-lab.md][https://github.com/jecinth011/SOC-daily_updates/blob/main/RESULTS%20AND%20OUTPUTS.md]` — Issues hit during setup and how they were fixed (wrong config files, `grep 514` matching `1514`, Wazuh service checks).

### 2. Windows Logging & Sysmon
- **Introduction to Sysmon**[https://github.com/jecinth011/SOC-daily_updates/blob/main/SYSMON.EXE-Configuration-Guide.md] — Installing Sysmon, learning Event IDs vs. Task Categories, and loading a custom XML config (`sysmon-net.xml`) so network and DNS events actually log.
- **Enabling Image Load (Event ID 7)**[https://github.com/jecinth011/SOC-daily_updates/blob/main/Image%20loading%20configuration.md] — Updating `sysmon-net.xml` to watch user-writable folders (`\Temp\`, `\AppData\`, `\Users\Public\`) for DLL loads and testing it safely with `rundll32.exe`.
- **Sysmon → Wazuh Integration**[https://github.com/jecinth011/SOC-daily_updates/blob/main/Sysmon%2B%20Wazuh.md] — Fixing the "active agent, zero alerts" gap by adding the `Microsoft-Windows-Sysmon/Operational` channel to `ossec.conf`.
- **Detecting DLL Loads in Wazuh**[https://github.com/jecinth011/SOC-daily_updates/blob/main/dll%20configuration%20.md] — End-to-end flow from Sysmon Event ID 7 to custom Wazuh rule `100100`, including case-sensitivity and filter fixes.
- **Windows Security Logs Deep Dive**[https://github.com/jecinth011/SOC-daily_updates/blob/main/Security_logs.md] — Reading XML views, `svchost.exe`/`taskhostw.exe` baselines (`T1036.005`), Access Tokens (`T1134`), Integrity Levels, and correlating Event `5379` (`T1555.004`) with Sysmon using UTC vs. local time.

### 3. Linux Logs & Log Forwarding
- **Sending Kali Logs to Wazuh (rsyslog)**[https://github.com/jecinth011/SOC-daily_updates/blob/main/kali%2Bwazuh.md] — Configuring Wazuh to listen on TCP `514`, forwarding Kali logs via `rsyslog`, and verifying delivery with a test `sshd` message (rule `5710`) in `/var/ossec/logs/alerts/alerts.json` and `tcpdump`.
- **Home SOC Lab, Part 1: `su` & `sudo` Activity**[https://github.com/jecinth011/SOC-daily_updates/blob/main/SOC%20LAB%20P1.md] — Generating failed `su` attempts and `sudo` usage on Kali, mapping Wazuh rule IDs (`5301`, `5402`, `5403`, `5501`, `5502`, `5503`, `5551`, `5557`), and seeing why spaced-out failures didn't trigger `5551`.

### 4. Attack Simulation & Detection
- **Home SOC Lab, Part 2: SSH Brute Force (Hydra & Wazuh)**[https://github.com/jecinth011/SOC-daily_updates/blob/main/SOC%20LAB%20P1.md] — Isolated lab test using Hydra against a local `testuser` account, monitoring `/var/ossec/alerts/alerts.json`, and mapping the chain to MITRE ATT&CK (`T1110.001` → `T1110` → `T1078` + `T1021.004`).

### 5. Threat Reading Notes
- **Behind the Scenes of Web Attacks**[https://github.com/jecinth011/SOC-daily_updates/blob/main/Behind-the-scenes-of-online-attacks-article.md] — Summary of Canali & Balzarotti (NDSS 2013) on high-interaction web honeypots, attacker workflows (scout → exploit → web shell → human login), and common post-exploitation goals.` — Creating the VM, installing Ubuntu Server, extending the root volume (29 GB → 57 GB), and installing Wazuh 4.14 all-in-one.
- **CRYPTOJACKING: Everything you need to know! [https://jesstheultracuriouswoman.substack.com/p/cryptojacking-the-attack-that-doesnt]-- the attack that doesn't even seem like a attack 
- `02-networking.md` — Bridged vs. NAT vs. Host-only adapters, SSH port forwarding (`2222` → `22`), and captive-portal Wi-Fi issues.
- `03-troubleshooting.md` — Issues hit during setup and how they were fixed (wrong config files, `grep 514` matching `1514`, Wazuh service checks).
