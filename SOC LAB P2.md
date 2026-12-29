# SOC Home Lab — Brute Force Detection with Wazuh & Kali

A self-built home SOC lab documenting detection engineering practice: generating a real attack (SSH brute force from Kali) and detecting/triaging it in Wazuh, with notes on controlled attack simulation and MITRE ATT&CK mapping.

> **Status:** Learning project. Steps are documented as I actually did them, including mistakes — this is a working log, not a polished walkthrough.

---

## Part 2

### 1) Isolate the network
This means the attack that we have conducted inside our virtual box must stay inside it, one thing is to avoid is using **Bridged Adapter** (this directly connects to the wifi host, which we don't want to happen). Safe alternatives are **NAT** and **Host Only Adapter**, hence isolating the network.

1.1) Kali Linux network settings — `<fill in>`
<img width="982" height="103" alt="image" src="https://github.com/user-attachments/assets/0699af69-2ed4-4ae7-ad31-fd0020f56cab" />


1.2) Wazuh-Ubuntu network settings — `<fill in>`
<img width="861" height="98" alt="image" src="https://github.com/user-attachments/assets/2a8f2ac2-4b2f-4dc0-908a-12096a9dee12" />


If 1.1 and 1.2 were done after you know the requirements, then shut down, restart it, and then ping Kali and Ubuntu-Wazuh so that they ping each other.

### 2) Use test accounts
This means other than default "root" and "administrator" account, you can use another customizable user. For this lab, I'm using `testuser`.
<img width="407" height="92" alt="image" src="https://github.com/user-attachments/assets/714bbd26-4e47-4dec-a11f-c4bf166a8549" />


### 3) Control the traffic flow
This is on the attacker's terminal (Kali), where we use the brute-force attacks per second rather than flooding the entire screen — an experiment on the findings on `rule.id`, `rule.mitre.tactics` and techniques, etc.

- 3.1) Protect CPU's usage
- 3.2) Drop the network false positives — firewall can block the attack before it can be seen as an alert
- 3.3) Real life attacks simulation

### 4) Verify log shipping first
Trying a few wrong password entries, as we have already tried on `su` to password reset in Part 1 ([commit](https://github.com/jecinth011/SOC-daily_updates/commit/3ac65e4fb3ead93bf049206c3c7d67a8aa4ed6325f677b65d593e7379914d05b)). This ensures that logging is okay for us to proceed to next step.

---

After reading of various articles- decided to separate the lab into two phases.

## Phase 1 — No separate agent
Wazuh agent and manager are on the same server — manually added a test user into it.

**1.1)** We added a new username into our Ubuntu-Wazuh server directly. This is us directly adding a user to the Wazuh agent and manager cause we don't have a separate agent.
```bash
sudo useradd -m <username>   # <username> is editable and -m is used to add username to home
sudo passwd <username>
```

**1.2)** Now we move to Kali Linux where our actual brute-force plays. We add a `.txt` file which consists of the passwords that will be checked one by one using Hydra (a decoder for us).
```bash
nano <password_file_name>.txt
```
```
123456
password
admin123
qwerty
letmein
nepal123
test1234
welcome1
changeme
<the actual password you added in your username>  
```

**1.3)** Now we use Hydra and give instruction to read every password one by one using Kali. First we install Hydra on Kali using this command:
```bash
sudo apt install hydra -y   # -y is the option yes that we implement to install hydra


```

```bash
hydra -l <username> -P <password_file_name>.txt ssh://<your_ip_address>
```

<img width="960" height="202" alt="image" src="https://github.com/user-attachments/assets/094458b1-ce17-40a7-a2cd-a7632da90ae5" />

**1.4)** Then following that, whether the list of commands has been executed or not — check it on Ubuntu:
```bash
sudo tail -f /var/ossec/alerts/alerts.json | grep --line-buffered '"id":'
```
<img width="1290" height="607" alt="image" src="https://github.com/user-attachments/assets/737925fe-df1b-4bcb-9bb2-93e8601fcd94" />

You'll be greeted with the information filtered (`grep`) by `"id"`, which is directed to `/var/ossec/alerts/alerts.json`.

## Phase 2 — Separate Wazuh server acting as the victim
A well-landscaped setup of victim, attacker, and defender.

Unfortunately this was my major limitation for the timeframe, cause it would freeze or crash my Windows. So for now this step was skipped!

---
<img width="840" height="162" alt="image" src="https://github.com/user-attachments/assets/f21a004b-29c0-4d3b-bee7-50564a307d93" />


## MITRE mapping
```
T1110.001 Password Guessing → T1110 Brute Force → T1078 Valid Accounts + T1021.004 SSH
```
<img width="1917" height="575" alt="image" src="https://github.com/user-attachments/assets/e8e25c5b-92ac-4de2-a3cd-5cd794a17032" />


---

## Lessons learned
- Always verify logs are shipping before running the real attack.
- Isolation (NAT/Host-Only) matters, even in a small home lab.
- Hardware limits are fine to document, not hide.
