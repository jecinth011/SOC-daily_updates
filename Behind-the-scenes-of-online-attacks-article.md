# Behind the Scenes of Attacks in Web: A Deep Dive into the Attacker's Mind

> A brief analysis of web attacks: deploying honeypots for data collection, emphasizing attacker behavior (red team) and more!

## Credit

This article is a learning summary of **"Behind the Scenes of Online Attacks: an Analysis of Exploitation Behaviors on the Web"** (NDSS 2013) by **Davide Canali** and **Davide Balzarotti**. All research and findings belong to them. Please read the original paper.

## Note from the Writer

As a newbie security writer, I go through multiple research papers every day to learn security terminology, tactics and techniques, active exploitation and new findings, with many tabs open and note-taking tools on the side.

On November 18, I stumbled across the paper "Behind the Scenes of Online Attacks: an Analysis of Exploitation Behaviors on the Web". I opened it and realized 30 minutes had already passed. So I'm sharing my key points here. Think of this as a guide to the original work.

## What the Research Is About

The main goal was to dig deeper into the attacker's **mindset**, not just the techniques they use. The authors found a lack of available information on crucial attacker behaviors.

Defense techniques keep changing because attackers keep modifying their attacks, which makes the attacker's goals and intentions an interesting thing to study.

Earlier techniques for analyzing attacker conduct were tested only on dummy (fake) websites. This hampers data collection because there are no real attacks, and most importantly no real attacker steps. The steps attackers take to interact with and poke around a target are the most crucial information a researcher needs. Other studies also relied on antivirus vendors that collect user reports instead of discovering the issues themselves.

Attackers target governments, top businesses, financial institutions and individuals, making it difficult for defenders to track attack patterns.

This research gives us the attack landscape and identifies the behavior behind each action performed **during and after** the exploitation of a web application.

## Investigation Resources

- **500 fully functional honeypot websites** deployed to observe attacker techniques across the world for 100 days. <!-- TODO: original said "100 words"; verify days in paper -->
  - [Honeypot](https://www.crowdstrike.com/en-us/cybersecurity-101/exposure-management/honeypots/): "cybersecurity mechanism that uses a manufactured attack target to lure cybercriminals away from legitimate targets"
- A **customized system** developed by the researchers that gives a clear picture of attacker movements.
- Data from **security vendors** that provided a general idea of flagged URLs, files and IP addresses. <!-- TODO: complete this line from the paper -->
- Applications deployed on the honeypots:
  - 5 common CMSs (blog, forum, e-commerce web app, generic portal, SQL manager)
  - 1 static website
  - 17 PHP web shells

## Investigation Findings

Using their customized system:

- 85,000 files created
- 6,000 attacks on 500 websites <!-- TODO: rewrite the "10 files / 2 to 3 times the average" point clearly from the paper -->
- 2,500 vulnerable applications deployed across 500 websites on 100 domains, hosted with 9 popular hosting providers <!-- TODO: verify numbers -->

## Survey by Commtouch and StopBadware

600 owners of compromised websites were asked to fill out a questionnaire about the attacker's actions during the exploitation of their website. The authors found the approach interesting but not reliable, since users with no security knowledge can't distinguish between threats, vulnerabilities, risks, incidents and events.

## References

- Canali, D., Balzarotti, D. *Behind the Scenes of Online Attacks: an Analysis of Exploitation Behaviors on the Web.* NDSS 2013.
