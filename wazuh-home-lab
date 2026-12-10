# Wazuh Home Lab

A personal SIEM lab I built to practise SOC work. Wazuh runs on an Ubuntu Server VM in VirtualBox, and my Windows laptop sends endpoint data to it through Sysmon.

I'm training as a SOC analyst. I built this lab to practise what I learn, and I wrote down every problem I hit along the way, because fixing problems is most of the real work.

---

## Lab at a glance

| Item | Details |
|---|---|
| **Host machine** | Acer Nitro V15, Intel i7, about 16 GB RAM, Windows |
| **Hypervisor** | VirtualBox |
| **VM operating system** | Ubuntu Server 26.04 LTS |
| **VM resources** | 4 vCPUs, about 5.3 GB RAM, root volume about 57 GB |
| **SIEM** | Wazuh 4.14, all-in-one (manager + indexer + dashboard) |
| **VM networking** | Adapter 1: NAT · Adapter 2: Host-only |
| **Remote access** | SSH from PowerShell through a VirtualBox port forward |
| **Endpoint** | Windows host with Sysmon (SHA256 hashing) |

---

## How it fits together

```mermaid
flowchart LR
    A["Windows host<br/>PowerShell + Sysmon"] -- "SSH: host port 2222 to guest port 22" --> B["Ubuntu Server VM<br/>Wazuh all-in-one"]
    A -- "Host-only network 192.168.56.0/24" --> B
    B -- "NAT adapter (internet for apt)" --> C(("Internet via phone hotspot"))
```

---

## What's inside

| File | What it covers |
|---|---|
| [01-setup.md](01-setup.md) | Creating the VM, installing Ubuntu Server, extending the disk, installing Wazuh |
| [02-networking.md](02-networking.md) | NAT, bridged and host-only adapters, port forwarding, SSH from PowerShell |
| [03-troubleshooting.md](03-troubleshooting.md) | Every problem I hit: what I saw, what I tried, what worked, what I learned |
| [04-step-by-step.md](04-step-by-step.md) | The whole build in order, plus every file and setting I used |

---

## Status

- ✅ Ubuntu Server VM running in VirtualBox
- ✅ Wazuh 4.14 all-in-one installed, dashboard connected to the API
- ✅ NAT + host-only networking, SSH access from PowerShell
- ✅ Sysmon installed on the Windows host and logging events
- ⏭️ Deploy the Wazuh agent on the Windows host
- ⏭️ Forward Sysmon logs into Wazuh and look at them in the dashboard
- ⏭️ Write and test my first custom detection rule

---
### What is a captive portal?

A captive portal is a login page that a Wi-Fi network makes you pass before it
gives you internet access. You see it in hotels, cafés, campuses and some home
internet services. Until you log in, the network only lets a few things through,
and it redirects your web requests to the login page.

The login is tied to the device that completed it. When my VM was in bridged
mode, it counted as a separate device on the network, so it never got logged in.
Ubuntu Server also has no browser, so it can't open the login page. That is why
`apt` downloads failed inside the VM even though my laptop had internet.


## What I learned so far

- A captive-portal Wi-Fi network can block a VM completely, because the VM cannot complete the browser login that the host can.
- Each VirtualBox network mode has a trade-off. Bridged is simple but depends on the network, and NAT is more reliable but needs port forwarding.
- After a restart, check that the Wazuh services are actually running. Don't assume they started.
- A Sysmon configuration file that is missing or not loaded means almost nothing gets logged.

---

## Note on privacy

This lab runs only on my own machine. Usernames, hostnames and passwords are replaced with placeholders, and I never commit install credentials or keys.
