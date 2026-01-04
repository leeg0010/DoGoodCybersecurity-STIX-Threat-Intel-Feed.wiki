I run a multi-honeypot deployment in my home lab. T-Pot, the community standard—Cowrie for SSH, Dionaea for databases, Elasticpot for Elasticsearch, Heralding for everything else. The goal: collect threat intelligence, understand attacker behavior, feed my security research.

Then I reviewed Shodan to see what they knew about me and I couldn't have been more surprised. 

**Tags:** `honeypot`, `dionaea`, `elastichoney`, `database`, `eol-product`, `self-signed`

They knew. Shodan knew. Which means every sophisticated attacker using Shodan reconnaissance knew.

I'd been fingerprinted.

## The Moment of Clarity

Staring at that Shodan page, I had to confront an uncomfortable truth: **I'd built the honeypot backward**.

I started with "what tools should I deploy?" when I should have started with **"what type of victim am I trying to emulate?"**

That's the kind of mistake you'd think I wouldn't make. I'm not new to this— years in cybersecurity operations, built automated triage systems that process millions of security events daily. I *know* how reconnaissance works. I *know* attackers check Shodan before wasting time on targets.

And yet here I was, running explicit honeypot signatures that announced themselves to anyone who bothered to look.

## What Shodan Saw (That I Missed)

**Port 3306 (MySQL):**
- Banner: `5.7.16`
- Salt pattern: `gaaaaaaaa`
- **Shodan Classification:** "Dionaea Honeypot"

That salt pattern is *hardcoded* in Dionaea. It's not trying to emulate a real MySQL instance—it's a research honeypot designed to capture malware, not blend in. Shodan's scanner sees that salt and immediately knows what it's talking to.

**Port 9200 (Elasticsearch):**
- Server header: `Apache`
- Response structure: Classic Elastichoney JSON
- **Shodan Classification:** "Elastichoney"

Elastichoney returns a generic Elasticsearch-like response, but the subtle differences in timing, headers, and content structure are enough for fingerprinting. Shodan catalogs these patterns. One query and attackers know it's a trap.

## The Question I Should Have Asked First

**"What victim am I trying to be?"**

Not "what honeypots can I run?" Not "what's the most comprehensive coverage?" But: *who am I pretending to be, and would that person actually run these services?*

The answer changes everything:

- **Small business?** They're not running Elasticsearch. They might have MySQL for a website database, but it's behind a firewall, not internet-facing.
  
- **Home server enthusiast?** They might expose SSH, maybe a web server, possibly Plex. Not seven different database protocols.
  
- **Misconfigured cloud instance?** Could have Redis or Elasticsearch exposed, but not alongside FTP and ancient MSSQL.

Each victim persona has a *plausible attack surface*. I had the attack surface of "someone who deployed every honeypot in the T-Pot menu even in spite of running nonstandard configurations!"

## The Configuration Rabbit Hole

Here's the thing about T-Pot: it's designed as a *research platform*, not a deception platform. The default deployment is "run everything, collect all the data." Thirteen containers. Twenty-five exposed ports. Maximum coverage.

Which is exactly what I deployed.

Then I started trying to make it stealthier.

**First Pass: Version Number Hardening**

My initial "fix" was updating Elasticpot to return `8.11.3` instead of the default version. Figured a modern version number would look more legitimate than something from 2015.

Shodan still tagged it as "Elastichoney." The version number doesn't matter when the HTTP response structure, timing characteristics, and error handling all match the honeypot signature database.

**Second Pass: Dionaea Service Reduction**

I disabled most of Dionaea's protocols—kept only MongoDB, thinking a single database service would blend in better than running MSSQL, MySQL, PostgreSQL, and FTP all from one container.

Still got fingered as "Dionaea Honeypot." Because port 3306 still returned that `gaaaaaaaa` salt pattern in the MySQL handshake. That's *hardcoded* in Dionaea's source. You can change the version string all day—the salt gives it away immediately.

**Third Pass: The "9 Port Compromise"**

I went through and disabled everything I thought was "too obvious"—MSSQL, SIP, TFTP, some of the exotic protocols. Brought the exposure down from 25+ ports to 9:
- SSH (22), Telnet (23) - Cowrie
- HTTP (80), HTTPS (443) - h0neytr4p
- MySQL (3306) - Dionaea  
- Redis (6379) - redishoneypot
- Elasticsearch (9200) - Elasticpot
- IMAPS (993), VNC (5900) - Heralding

Nine services. Still got tagged as a honeypot.

Because even if you can't identify *which* honeypot each port is running, nine different services on a single IP with self-signed certs (`Internet Widgits Pty Ltd`) doesn't match any real-world victim profile.

**The Realization:**

Every iteration was tactical—"hide this signature," "reduce that exposure," "update this version." I was playing whack-a-mole with Shodan's fingerprinting instead of stepping back and asking the strategic question.

I finally pulled up Shodan scans of *real* compromised small business servers. They had 2-3 services exposed. Maybe SSH for remote admin, HTTP/HTTPS for their website, occasionally a database if they're running something like WordPress. They don't have FTP (outdated), they don't expose Elasticsearch (enterprise-scale), they definitely don't run Redis + MySQL + Elasticsearch together.

The "9 port compromise" was still six services too many for any plausible victim persona.


## The Deprovision Decision

So I shut them down. Dionaea, Elasticpot—gone.

The new attack surface: **someone running a home server with SSH exposed and a web application**. Common. Boring. Not obviously a honeypot.

## What Changed (And What Didn't)

Here's what I'm watching for: **Do I get better quality intelligence now that I'm harder to fingerprint?**

The goal isn't volume—I already had that. The goal is capturing *real attack behavior*, not attacker tools testing whether honeypots respond correctly. I want to see:
- Actual exploitation attempts (not reconnaissance probes that stop when they see Dionaea)
- Post-exploitation activity (commands run after successful "compromise")
- Malware downloads and C2 callbacks
- Campaign patterns that treat my honeypot like a real victim

## The Bigger Lesson: Ask "Why" Before "How"

This isn't just a honeypot story. It's a reminder that **tactical execution without strategic thinking leads to wasted effort**.

I built a technically functional honeypot farm. It collected data. It logged attacks. But it didn't answer the question I actually cared about: *"What are attackers doing to real victims?"*

Because the moment they saw my Shodan fingerprint, I stopped being a "real victim" and became "that honeypot guy's research project."

If you're building security infrastructure—honeypots, logging, detection, whatever—ask yourself:

1. **What am I trying to learn?** (Not "what can I deploy?")
2. **Who am I trying to emulate?** (Not "what's the most coverage?")
3. **What would make my target obvious?** (Not "what features can I enable?")
4. **How will I know if I'm succeeding?** (Not "how many events am I collecting?")

I've been doing cybersecurity long enough to know better. And I still got it wrong.

That's not a confession of incompetence—it's an acknowledgment that **learning happens in production, even when you have experience**. You build, you observe, you realize your assumptions were wrong, you adjust.

The difference between experienced practitioners and beginners isn't that we don't make mistakes. It's that we recognize them faster, adjust quicker, and (hopefully) don't make the same mistake twice.

## What Happens Next

I'm giving it two weeks. Watching for:

- **Shodan re-scan results:** Do they drop the `honeypot` tag?
- **Attack sophistication:** Do I see more post-exploitation activity?
- **Attacker persistence:** Do successful "compromises" lead to follow-on actions?
- **Malware diversity:** Do I capture different payloads than when I was obviously a honeypot?

If the quality of intelligence improves, I'll know the deprovisioning was the right call. If I just see less volume with no change in behavior, I'll reconsider.

Either way, I'm asking the right questions now:

**What victim am I pretending to be?**

And more importantly: **Would I fall for it?**

---

*This is part of my ongoing series documenting what it's like running a home security operations center—mistakes, lessons, and all. If you're interested in the technical details of my setup or want to see the threat intelligence I'm collecting, check out my other posts on Igor (my automated triage system) and the attack campaigns I'm tracking.*

*Follow along: I'm documenting this journey because I think people deserve to understand what threats are out there and how defenders actually work—including when we screw up and have to fix it on the fly.*
