# 01 · Setup

How I built the VM and installed Wazuh. Network settings are in [02-networking.md](02-networking.md), and problems are in [03-troubleshooting.md](03-troubleshooting.md).

## Lab overview

| Item | Value |
|---|---|
| Host | Windows laptop |
| Hypervisor | VirtualBox |
| Guest OS | Ubuntu Server |
| SIEM | Wazuh 4.14, all-in-one |
| RAM | About 5.3 GB |
| Root volume | About 57 GB after extending |

> The [Wazuh quickstart](https://documentation.wazuh.com/current/quickstart.html) recommends more RAM (8 GiB) than my VM has.

**All-in-one** means the manager (analyses events), indexer (stores them) and dashboard (displays them) run on one machine.

## 1. Create the VM

VM name, disk size and ISO file used.

## 2. Install Ubuntu Server

Note the options you chose, such as LVM and OpenSSH.

## 3. Extend the root volume

The root volume was about 29 GB. I extended it to about 57 GB using the GUI.

## 4. Install Wazuh

I used the Wazuh 4.14 installation assistant:

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
```

The installer generates login credentials. **Never commit them or `wazuh-install-files.tar` to GitHub.**

## 5. Check that it works

```bash
sudo systemctl status wazuh-manager wazuh-indexer wazuh-dashboard
```

All three should show `active (running)`.



