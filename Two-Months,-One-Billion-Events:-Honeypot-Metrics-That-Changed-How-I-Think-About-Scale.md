**February 9, 2026**

I deployed my T-Pot honeypot on November 14, 2025. Eighty-eight days ago. In that time, my home lab has ingested over **one billion security events**.

Let me say that again: **1,033,049,263 events**. From a single honeypot. In my spare bedroom.

## The Numbers Nobody Tells You About

When you read honeypot research papers, they talk about "attack vectors" and "threat landscapes." They don't tell you what it actually *feels* like to watch 9.6 million events roll in every single day.

**Daily Average:** 9,654,666 events  
**Peak Day:** January 2, 2026 — **118,395,748 events** (12x normal)  
**Sustained Load:** 8.2 million honeypot events/day for 88 consecutive days

That January 2nd spike wasn't a DDoS. Wasn't a targeted attack. Just the internet being the internet—some botnet woke up, some campaign launched, some scanner decided to map the world. And my little honeypot in the DMZ recorded every single interaction.

## What Two Months Taught Me

**1. Scale changes everything**

When you're processing millions of events per day, architecture decisions that seem academic become operational nightmares. Log shipping, index management, storage growth, query performance—it all matters when you're at billion-event scale.

**2. The attacks never stop**

88 consecutive days. Not a single quiet day. The internet is dangerous 24/7, and if you're listening, you'll hear it. VNC scanners from China, SSH brute-forcers from Russia, SMB exploits from botnets that don't even know who they're working for.

**3. Context is everything**

Raw event counts are useless. "118 million events" doesn't tell you anything until you know it was mostly p0f fingerprinting and Suricata flow records, not actual exploitation attempts. Enrichment and AI event analysis are requirements to sort the data into meaningful buckets. 

**4. You can't do this without automation**

If I tried to manually review today's traffic at one second per event, it would take **112 days of nonstop work**. For *one day* of logs. Igor triages this automatically, filters out 98%+ as noise, and flags only what matters. Without that automation, honeypot research at this scale is impossible.

Two months in, one billion events collected, and I'm just getting started.