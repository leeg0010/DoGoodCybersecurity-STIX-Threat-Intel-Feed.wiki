# Being Watched: When Recon Becomes Targeting

**December 24, 2025**

During a review of my honeypot traffic I came across an anomaly I didn't expect—not an exploit campaign, not a botnet, but the sort of daily webtraffic to my honeypot that I can only dream of for this post. 

Every 75 seconds, for the past three days, a single IP from Iran has been checking my homepage without fail. In the months my home lab has included a honeypot I've seen attacks and recon, but this is my first time knowing I'm being hunted.


## What Makes This Different

I've watched thousands of attacks hit my honeypots. Most follow patterns you can set your watch to:

- **Internet scanners**: Hit everything with a pulse, catalog it, move on
- **Exploit campaigns**: Recon through payloads hitting the CVE of the day, disappear when nothing sticks
- **Botnet recruiters**: Brute force SSH, default credential sprayers and nightmare fuel targeted passwords. 
- **Script kiddies**: The z-map scanner user-agent is the giveaway.

This doesn't fit any of those boxes. They:
- Only request `GET /` — the homepage, nothing else
- Use `curl/7.88.1` — no exploit payloads, no probing
- Hit both ports 80 and 443 — checking availability, not exploiting
- Never deviate from schedule — 75 seconds, on the dot, 24/7
- Never go deeper — no path traversal, no /admin probes, nothing

They're not trying to break in. They're taking attendance.

## How does this predator see me? 

My honeypot serves a branded homepage. Big, proud banner: "DoGoodCybersecurity — Defensive Security Research." Keywords that scream "this is security infrastructure," but it's only reachable via naked IP. I don't have DNS records for a threat actor to keyword search to find me. 

GreyNoise reports that this is just me. No mass scanning reports from our suspect IP. They're not shotgunning the internet. They're watching me.

The clockwork precision screams automation—I'm in a database somewhere, probably labeled "cybersecurity entities to monitor" but in Farsi, and that is deeply uncomfortable.

As someone newly pretending to be a Security Researcher I find that I need to beat back my SOC Paranoia. I know that I'm both:
- **A Hardened target** (I hope)
- **A High-value target** (research data, unpublished vulns, threat actors can assume all sorts of information I should have)

Ransomware ops should find I'm too much work. APT groups can conduct the range of cyber evil. Initial access brokers might catalogue us—leverage for later.

The question I can't shake: which list am I on?

## Hello Again Iran

My first deployment was a year in the Persian Gulf, and the region left its mark on me. There's nothing I can say to meaningfully speak to the situation on the ground, so suffice to say that with all the economic sanctions and state-sponsored APTs, the cyber climate is one with so many actors a cautious practitioner should avoid.  

What stands out: this IP isn't obfuscated. Iranian APT groups usually route through compromised boxes in neutral countries. Seeing a direct Tehran IP suggests this is reconnaissance, not operations, but who does recon from a country every actor worth their salt BLOCKS? 

But recon comes before operations. Always.

## If This Weren't a Honeypot: How I'd Harden

Here's where the cyber self-defender earns their mental exercise. If this were production infrastructure—my actual network, not a research lab—I'd be moving fast:

**1. Geographic Blocking**

Geoblocking is trivially bypassed and creates accessibility problems. I get it. But when you're facing persistent reconnaissance from a state-nexus region, defense-in-depth means "make them spend resources."

**2. Rate Limiting**

No legitimate user polls every 75 seconds for days. Rate limiting forces them to either slow down (more detectable over time) or switch infrastructure (reveals how distributed they really are).

**3. Honeytokens**

Serve unique tracking IDs in responses:
```html
<!-- uid=IR-20251224-001 -->
```

Then watch for that UID in:
- Pastebin dumps
- Underground forums  
- Threat intel feeds

If it shows up, you know they're sharing recon data downstream.

**4. What can I assume they know?**

Zero-trust internally. Network segmentation. IR playbooks ready. 

That's what I'm supposed to say, but a review of my logs shows nothing to indicate that our wayward Iranian even knows that the webpage is a honeypot. When all of your logs indicate they're just fans of your fake blog...  

## The Game is Afoot

There's something different about *persistent* surveillance versus random attacks. 

A drive-by scan? That's Tuesday. Some bot hitting my SSH honeypot with `admin:admin`? Background noise.

But 3,564 requests over seven days, same Iranian IP, perfect 75-second timing, watching specifically me? That's personal.

I keep running scenarios:
- **Best case:** "Cybersecurity" got me on a keyword list, let's hope they don't think I'm a Fed or someone worth hacking. 
- **Likely case:** I've just signed up for my own cyber mugging and I don't know if I'll see the knife before it stabs me. 
- **Nightmare case:** This recon phase ends and the operation phase begins

The risk profile for security researchers is weird. I'm not protecting revenue or customer PII—just research, methodology, and sometimes the identities of threat actors. If I were actively researching Iranian APT campaigns? My assumptions just get spookier. 

## What I'm Actually Doing

The irony: because this *is* a honeypot, my strategy is to buckle up and keep watching. 

**I'm letting them keep watching.**

Every request is intelligence:
- Their methodology
- Operational tempo  
- Attribution breadcrumbs
- Surveillance tradecraft

They haven't even fingerprinted the rest of my honeypot infrastructure and I wonder if they will.

But I'd be lying if I said I wasn't nervous. The line between "interesting research subject" and "oh no they're pivoting to my actual infrastructure" is thinner than I'd like.

## Takeaways

**Anomalies matter.** 81% of traffic from one country isn't normal. Investigate.

**Passive recon comes first.** They're watching now. They might move later.

**Intel flows both ways.** While they profile me, I'm profiling them. Defenders generate data too.

**"Hard target" ≠ "safe target."** Sometimes it means "interesting target."

## Right Now

I'm monitoring. Documenting. The Game is Afoot, and I'm ready to share IOCs if this escalates.

But as I watch request 3,565 arrive right on schedule—75 seconds past the minute, like clockwork—I'm reminded that cybersecurity is ultimately about people.

Somewhere in Tehran, someone decided I'm worth watching.

In my lab, I've decided they're worth watching back.

We're both collecting intelligence. The game is who moves first.

---

LeeG0010 - DoGoodCybersecurity  
"Doing Good on a Dangerous Internet" 

---
