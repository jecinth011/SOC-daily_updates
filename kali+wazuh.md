# Sending Kali logs to Wazuh with rsyslog

I'm a SOC beginner, learning to use both Kali and Wazuh. These are my notes as I go, including the mistakes I made.

My goal is to see my own small attacks in Wazuh and later write rules for them. This first part is just getting Kali's logs into Wazuh.

## My setup

| Machine | Role | IP |
|---|---|---|
| Ubuntu Server VM | Wazuh (receives logs) | UBUNTU IP  |
| Kali VM | Sends logs | KALI IP  |

Both run in VirtualBox on the same host-only network.

`Kali (rsyslog) -> TCP 514 -> Wazuh -> alert`

## 1. Wazuh side

I opened the config file:

```bash
sudo nano /var/ossec/etc/ossec.conf
```

I added this at the bottom and saved it:

```xml
<ossec_config>
  <remote>
    <connection>syslog</connection>
    <port>514</port>
    <protocol>tcp</protocol>
    <allowed-ips>192.168.56.0/24</allowed-ips>
  </remote>
</ossec_config>
```

Then I restarted Wazuh and checked the ports:

```bash
sudo systemctl restart wazuh-manager
sudo ss -tlnp | grep -E ':(514|1514)\b'
```

I should see both. 514 is for syslog (my Kali), 1514 is for Wazuh agents.

## 2. Kali side

I made the rsyslog folder (if missing) and the forwarding file:

```bash
sudo mkdir -p /etc/rsyslog.d
echo '*.* @@192.168.56.102:514' | sudo tee /etc/rsyslog.d/90-wazuh.conf
```

`*.*` means all logs and `@@` means TCP.

I checked that rsyslog reads this folder, then restarted it:

```bash
grep -n "rsyslog.d" /etc/rsyslog.conf
sudo systemctl enable rsyslog
sudo systemctl restart rsyslog
```

Then I tested the connection. It should say `open`:

```bash
nc -zv 192.168.56.102 514
```

## 3. Testing

On Kali, I sent a fake failed login:

```bash
logger -p auth.info -t sshd "Failed password for invalid user fakeuser3 from 192.168.56.103 port 22 ssh2"
```

On Wazuh, I searched for it:

```bash
sudo grep fakeuser3 /var/ossec/logs/alerts/alerts.json
```

I got rule **5710** (login attempt using a non-existent user), level 5. So the connection works. NOTE : it was a connection dumping - hence no proper analyzing of alerts - just a fun way to test the connection that i made to connect with wazuh and kali 

## Problems I faced

- **Edited the wrong file.** I was changing a copy (`ossec.conf.save`) in Windows. Wazuh only reads `ossec.conf` inside the VM.
- **1514 is not 514.** `grep 514` also matched 1514, so I thought it was listening when it wasn't.
- **Test log gave no alert.** I had typed the message wrong. The wording has to match what Wazuh's sshd rules expect.
- **Seeing if logs arrive.** `sudo tcpdump -i any -nn -A port 514` on Wazuh showed me the raw messages.
