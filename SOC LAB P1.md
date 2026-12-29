# Home SOC Lab, Part 1: Failed `su` and Sudo Activity in Wazuh

## Objective
I built this lab to learn what a SOC L1/L2 analyst actually does. In Part 1, I generate some activity, then read and understand the alerts using Wazuh’s built-in rules.

## Lab Setup
| Role | Machine |
|---|---|
| Attacker | Kali Linux |
| Defender | Ubuntu Server with Wazuh 4.14 |
| Virtualisation | VirtualBox |
| Log forwarding | rsyslog from Kali to Wazuh (TCP 514) |

This was a simulated local attack: the `su` attempts happened on Kali itself, and Wazuh received the logs.

## What I Did
1. From my custom user `testuser`, I tried to switch to the default `kali` user with a wrong password.
2. Wazuh fired **5301**, a failed `su` attempt.
3. I repeated it and checked how the alerts appeared.
4. A login session and `sudo` activity followed, and I tracked those too.

<img width="1112" height="412" alt="image" src="https://github.com/user-attachments/assets/cc9536e0-6e67-4916-9d4e-2f33a9afbe41" />


## Noise I Skipped
Some alerts only showed the tools I was using, such as Snipping Tool and OneNote. They had nothing to do with this test, so I treated them as noise.

<img width="1478" height="427" alt="image" src="https://github.com/user-attachments/assets/db40e288-b2d7-427f-a8ec-7fffe59d0502" />


## Rule IDs
| Rule ID | Meaning in simple words |
|---|---|
| 5301 | Failed attempt to switch user with `su` |
| 5402 | Successful `sudo` to root |
| 5403 | First time this user ran `sudo` |
| 5501 | Login session opened |
| 5502 | Login session closed |
| 5503 | User login failed (PAM) |
| 5551 | Multiple failed logins in a short time |
| 5557 | Password check failed (`unix_chkpwd`) |

## Timeline
| # | Time | Rule ID | Event |
|---|---|---|---|
| 1 | 12:15:11.062 | 55-- (cut off) | PAM authentication check |
| 2 | 12:15:11.069 | 5503 | Login failed |
| 3 | 12:15:12.759 | 5301 | Failed `su` |
| 4 | 12:15:16.662 | 5557 | Password check failed |
| 5 | 12:15:16.673 | 5503 | Login failed |
| 6 | 12:15:18.831 | 5301 | Failed `su` |
| 7 | 12:15:26.756 | 5501 | Session opened |
| 8 | 12:19:12.943 | 5503 | Login failed |
| 9 | 12:19:16.342 | 5403, 5501 | First `sudo` and session opened |
| 10 | 12:19:16.351 | 5502 | Session closed |
| 11 | 12:19:16.524 | 5557 | Password check failed |
| 12 | 12:19:28.140 | 5402 | Successful `sudo` to root |
| 13 | 12:19:28.143 | 5501 | Session opened |
| 14 | 12:19:28.149 | 5502 | Session closed |
| 15 | 12:19:35.611 | 5402 | Successful `sudo` to root |
| 16 | 12:19:35.624 | 5501, 5502 | Session opened and closed |

## Findings
- I manually typed wrong passwords in `su` to see which rule IDs would fire. I saw **5301**, **5503** and **5557**.
- I often saw failed logins together with **5301**, **5503** and **5557**.
- **5551 did not fire.** I had only three 5503 failures, spread over about four minutes. By default, the rule needs 8 within 180 seconds.
- One rule alone did not tell the full story. I connected the events by time: **failed logins → successful session → `sudo` to root**.
- A failed login alone is low confidence. When root access follows shortly after, it is worth investigating.

## Conclusion
In Part 1, I learned that an alert is only the starting point. I had to check what happened before and after it, separate noise from useful events, and put them in time order. Here I knew the activity was my own test. In a real environment, I would need to verify whether the user was actually allowed to do this.

## Limitations
- This was a small, controlled test by me, not a real attack.
- I only used built-in Wazuh rules.
- I have not learned decoders or custom rule writing yet.

## What’s Next: Part 2
- Learn how decoders and rules work.
- Run a brute force test in my own lab.
- Try writing and testing my first custom rule.
