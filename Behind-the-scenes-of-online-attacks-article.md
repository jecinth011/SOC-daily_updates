# Behind the Scenes of Attacks in Web: A Deep Dive into the Attacker's Mind

*A brief analysis on web attacks: deploying honeypots for data collection - emphasizing on attacker’s behavior (red team) and many more!*

> **A small note from the writer:** Thank you to Davide Canali and Davide Balzarotti for their paper, *Behind the Scenes of Online Attacks* (NDSS 2013). This research and its findings credit goes to Davide Canali and Davide Balzarotti only.

As a newbie security writer, I go through research papers every day to learn security terminology, tactics, techniques, active exploitation and new findings. I keep multiple tabs open with note-taking tools on the side. On November 18, I stumbled across this paper, opened it, and realized 30 minutes had already passed. So here are my key points from the research. Think of this as a guide that points you to the original work. I still advise you to go checkout their work which led me to write a whole article for this. I will try to keep a brief summary of the research and major points that this research has presented to us.

## Research Introduction

The main goal of the paper was to go into the attacker’s mindset, not just the techniques they use. The authors found that there is a lack of information that had sufficiently detailed what an average attacker does during and after a website is compromised.

Before this research: honeypot studies mostly used fake (“mock”) applications. With a fake site, no real attack can succeed, so everything the attacker does after exploitation is missed. Those steps are the information a researcher needs most. Antivirus companies tried to fill the gap with user reports.

Survey by Commtouch and StopBadware, where 600 owners of compromised websites were asked what the attacker did. It is interesting, but the drawbacks were there: **automation or feasibility**, and users who aren’t security experts can’t differentiate one attack from another.

They further explained about repeated attacks targeting governments, big companies and individuals, causing financial and intellectual property loss, which makes it hard for defenders to track patterns. This research’s main goal is to give us a general picture of the attack landscape and the behavior behind each action performed during and after exploitation of a web application.

Their study was phased into two parts:

- **Exploitation:** techniques the attackers use to break in.
- **Post-exploitation:** why they break in, meaning their goals and targets.

SQL injection and XSS were skipped. Their honeypot targets criminals who want to gain and keep control of a web application, often to make it part of a larger malicious setup, such as a C&C server for a botnet.

It is an interesting approach but the research gets more interesting as we dig deeper into their findings and discovery. So here comes the fun part!

## Investigation Resources

500 fully functional honeypot websites were observed for 100 days:

- A customized system built by the researchers to log and analyze attacker moves that acted like a tracker.
- Real, vulnerable applications: five common, notoriously vulnerable CMSs (a blog, a forum, an e-commerce app, a generic portal and a SQL manager), plus 1 static website and 17 PHP web shells.
- Security vendors’ tools give a general idea of how a file, URL or IP is flagged, like VirusTotal, AbuseIPDB etc.

## How the Honeypots Were Built

### Honeypot Background

A [honeypot](https://www.crowdstrike.com/en-us/cybersecurity-101/exposure-management/honeypots/) is a decoy system built to lure attackers away from real targets. Throughout the research, we will see the significance of honeypots playing a big role in data collection.

- **Client honeypots vs server honeypots:** Their study emphasized using server honeypots, which expose vulnerable services to attract attackers, vs one which study exploits only.
- **Low-interaction** honeypots only simulate services, i.e. Honeyd, Leurré.com, SGNET. They are limited but useful for network probes. **High-interaction** honeypots offer a real environment and give much better insight into attacker behavior, but cost more to run (example: HIHAT, which ran only a few days and mostly saw benign crawlers). At the end, they decided to use high-interaction honeypots.
- Earlier work by John et al. built honeypots from search-engine logs, but low-interaction pages are easily spotted as traps by humans. Interesting but not a reliable approach!!

### Setup (HoneyProxy)

- 100 domains, each with 5 websites (a main site and 4 subdomains), making 500 sites. They were spread across popular hosting providers in the US, France, Germany and the Netherlands, with domains split evenly across .com, .org and .net.
- A small proxy script on each site forwarded traffic to 7 isolated virtual machines on VMware, which hold the real vulnerable apps. This centralized the data collection.
- The proxy added two headers: `X-Forwarded-For` (the real visitor IP) and `X-Server-Path` (which site the request came from).
- Two WordPress blogs were deployed, one with CAPTCHA on comments and one without. The CAPTCHA blog received no posts.

### Containment and Safety

- All outgoing traffic was blocked with iptables. Only the IRC port 6667 was allowed, to watch botnet activity.
- The web server ran as a non-privileged user, with only three services running (Apache, sshd, mysqld).
- VMs were restored to a clean snapshot at regular intervals.
- Spam posts were hidden so they never reached real users or search engines.

However, they do not guarantee protection and were unable to avoid zero-day exploits. This was considered an exception to their investigation.

## Data Collection and Analysis

- Collected HTTP request logs, and files uploaded or modified by attackers.
- 9.5 GB of logs (about 11M GET and 1.9M POST requests) from more than 73,000 IPs in 178 countries, with 11,000+ distinct user-agents.
- 85,567 files extracted (34,259 unique), sorted into 10 categories and clustered by similarity (ssdeep, sdhash) after normalizing them (removing comments, deobfuscating PHP, stripping HTML).

## Findings: the “Typical Attack Profile”

A scout bot visited the site first, often hiding its user-agent or posing as a search engine. To their surprise, a few seconds later a second bot ran the real exploit and usually uploaded a web shell, often several times to make sure it worked.

About three and a half hours later, a human attacker logged in through that shell for a session of around 5 minutes.

The first real attack arrived just 4 hours 30 minutes after deployment, so new sites get found quickly, mostly through search engines and “dorks”. Bots could be spotted by their fast requests and by never loading images or CSS. Once inside, most attackers ran active commands and uploaded files, and many brought their own shell because shells made by others often contain backdoors.

They found defacers: teenagers and IRC botnet owners. The major discovery was that it was a repeated pattern followed across the deployed honeypots.

## The 13 Attacker Goals

Most attackers had one clear goal, and only 14% uploaded files from more than one category. The most common goal was setting up a second stage (web shells, backdoors, downloaders), used by nearly half of attackers (49.4%). Defacements and IRC botnets came next, each used by roughly one attacker in four (27.7%), and many defacers just wanted to show off and gain fame. Spamming (9.3%) and phishing (6.3%) were less common, and everything else was in the low single digits: DoS and brute-forcing tools, scanners, custom attacks, information gathering, privilege escalation, drive-by downloads and link farming. Proxying and traffic redirection was the rarest at about half a percent.

## Conclusion

I was always curious about attacker’s tactics and their intentions behind their actions. Despite continuous bots and false alarms, I got a pattern in which the same few steps repeat: scout, exploit, upload a shell, log in hours later. That is a pattern defenders can learn to spot.

A decade old research giving us general information about the attack landscape. But as a beginner, it showed me how to think about attacker behavior, not just attack techniques. Next, I want to explore how these patterns show up in logs in my own lab.

## Sources

- Canali, D., Balzarotti, D. [*Behind the Scenes of Online Attacks: an Analysis of Exploitation Behaviors on the Web*](https://www.s3.eurecom.fr/docs/ndss13_canali.pdf), NDSS 2013.
- Canali, D., Balzarotti, D. [Presentation slides](https://www.ndss-symposium.org/wp-content/uploads/2017/09/Presentation12_4.pdf), NDSS 2013.
- [What is a honeypot? (CrowdStrike)](https://www.crowdstrike.com/en-us/cybersecurity-101/exposure-management/honeypots/)
