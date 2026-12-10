# 03 · Troubleshooting log

This lab did not work on the first try, or the second. Each fix I made led to a new problem. This page follows them **in the order they happened**, with this pattern for each one:

**Problem → What I did → Result (and the next problem it led to)**

## The chain at a glance

```mermaid
flowchart TD
    A["1. Captive portal blocks the VM's downloads"] --> B["2. apt errors on the hotspot (clock and lock)"]
    B --> C["3. Wazuh installs successfully"]
    C --> D["4. Bridged mode is very slow on the hotspot"]
    D --> E["5. Wazuh services are down after reopening the VM"]
    E --> F["6. Laptop and VM need a private link, so I add host-only"]
    F --> G["7. Sysmon logs almost nothing"]
    G --> H["Next: Wazuh agent + Sysmon logs into Wazuh"]
```

---

## 1. The captive portal blocked the VM's downloads

### What is a captive portal?

A captive portal is a login page that a Wi-Fi network makes you pass before it gives you internet access. You see it in hotels, cafés, campuses and some home internet services. Until you log in, the network only lets a few things through and redirects web requests to the login page.

The login is tied to the device that completed it. In bridged mode, my VM counted as a separate device on the network, so it never got logged in. Ubuntu Server also has no browser, so it can't open the login page.

### Problem

`apt update` and downloads inside the VM failed, even though my laptop had internet.

**How to spot it:** if the host has internet but the VM doesn't, run this inside the VM:

```bash
ping -c 3 8.8.8.8
curl -I https://example.com
```

A failed connection, or a redirect instead of a normal response, usually points to a captive portal.

### What I did

- Tried bridged networking on my home Wi-Fi. It did not solve the problem.
- Connected my laptop to my **phone hotspot**, which has no login page, and kept the VM on bridged mode.
- Reached the VM by SSH from PowerShell.

### Result

The VM now had a route to the internet, **but `apt` still failed**, which led to problem 2.

---

## 2. `apt` errors on the hotspot (clock and lock)

### Problem

Even on the hotspot, `apt update` gave errors related to the system clock and an `apt` lock.

> ✏️ **TODO:** Configure SSH into my VM Oracle Box
> Clock settings
> Configure Ip address, get inside the SSH using commands to get started with Wazuh

### What I did

> ✏️ **TODO:** 
> changed to local time cause synchronization was creating more problems for me.
> Use ip-4 a in ubuntu to see the ip address of my ethernet so that i can use that to install wazuh using powershell in admin priveliges.

### Result

`apt update` worked. I also extended the root volume from about 29 GB to about 57 GB, because Wazuh needs space to store data:

```bash
sudo lvs
sudo lvextend -r -l +100%FREE /dev/mapper/ubuntu--vg-ubuntu--lv
df -h /
```

With `apt` working, I installed Wazuh 4.14 (all-in-one). The installation finished. Then the next problem appeared.

---

## 3. Bridged mode was very slow on the hotspot

### Problem

The VM was reachable, but everything over the bridged adapter was very slow.

### What I did

- Changed Adapter 1 from **Bridged** to **NAT**.
- Added a VirtualBox port-forward rule (host port 2222 to guest port 22), so I could still reach the VM:

```powershell
ssh -p 2222 <username>@127.0.0.1
```

- I planned a snapshot named `before-nat` before making the change.

### Result

SSH worked again and the connection was more reliable. But when I closed the VM and opened it later, I found problem 4.

---

## 4. The Wazuh services were not running after reopening the VM

### Problem

The dashboard could not connect after I reopened the VM. `wazuh-manager` had failed with a **startup timeout**.

### What I did

I checked the services and started them manually:

```bash
sudo systemctl status wazuh-manager wazuh-indexer wazuh-dashboard
sudo systemctl start wazuh-manager
journalctl -u wazuh-manager --no-pager | tail -n 50
```

### Result

The dashboard's API connection showed as **online** again.

**Possible contributing factor:** my VM has about 5.3 GB of RAM, which is below the 8 GiB the Wazuh quickstart recommends. I haven't confirmed that this is the cause.

> ✏️ **TODO:** If you later find the real cause, or set the services to start at boot, add it here.

---

## 5. NAT hid the VM from my laptop, so I added a host-only adapter

### Problem

With NAT, the VM can reach the internet but my laptop can't reach it directly. To deploy the first Wazuh agent on my Windows laptop, the two machines needed a private path to each other.

### What I did

Added a second adapter (Adapter 2) in **host-only** mode. Adapter 1 stays NAT for internet.

### Result

The VM received an address in the `192.168.56.x` range by DHCP. Now NAT handles the internet and host-only handles the private link.

---

## 6. Sysmon logged almost nothing

### Problem

After installing Sysmon on my Windows laptop, it reported **"No rules installed"**, and only a few event types were being logged:

| Event ID | Meaning |
|---|---|
| 1 | Process created |
| 3 | Network connection |
| 5 | Process terminated |
| 7 | Image (DLL) loaded |
| 16 | Sysmon configuration changed |

Only events 1, 5 and 16 appeared.

### What I did

Loaded a proper configuration file.

> ✏️ **TODO:** Add the exact command (for example `sysmon64 -c <config-file>.xml`) and the name and author of the config you used.

### Result

**Event 3** (network connections) started to appear. I left **Event 7** off on purpose, because it creates a very large number of events and I want to keep the lab quiet while I learn.

---

## What's next

- Deploy the Wazuh agent on Windows and check that it connects.
- Forward the Sysmon log (`Microsoft-Windows-Sysmon/Operational`) into Wazuh.

---

## What this taught me

- Fixing one problem often uncovers the next one. The goal is to keep going until the whole chain works.
- Always test the basics from inside the VM first (`ping`, `curl -I`, `ip -br a`), before blaming the application.
- After every restart, check the Wazuh services before assuming anything else is wrong.
- Take a snapshot before changing network settings.
