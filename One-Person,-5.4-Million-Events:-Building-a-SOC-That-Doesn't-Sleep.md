Christmas morning. While I'm reviewing my honeypot traffic over my redbull, Igor has already triaged tens of thousands of security events overnight. Hundreds flagged for my attention. Over 99% of the noise filtered out.

I never touched an alert.

## The Problem: No one survives Alert Fatigue after 5 million events. 

If I spent one second per event on today's traffic, that's **63 days of nonstop log review**. For one day of logs.

The math doesn't work.

My home lab generates:
- **5.4 million security events daily** — firewall logs, IDS alerts, honeypot interactions
- **Hundreds of thousands of attacks** — VNC scanners, database exploits, SMB probes hitting the honeypot
- **600,000+ IDS detections** — Suricata screaming about everything

I wanted to do security research but needed to guarantee my cyber safety while doing so. 

So I built Igor. 

## What Igor Actually Does

Igor sits between my security stack (pfSense, Suricata, Zeek, T-Pot honeypots) and me. Every event gets data laked in Elasticsearch, and Igor triages it within seconds using a multi-tier decision engine:

**Tier 1: Fast-Path Intelligence (98.9% of events)**

Most events don't need deep analysis:
- TCP handshake anomalies? Context event, allow.
- Zeek DNS logs? Network telemetry, allow.
- Discord domains in traffic? My gaming rig, ignore.
- Internal network ICMP? Normal operation, allow.

Igor handles these with deterministic rules—no LLM needed, sub-second processing, tens of thousands of events categorized as routine context.

**Tier 2: Noise Filtering (~17% of events)**

Some events are just noise:
- Repeated benign patterns
- Known-good services
- Internal network chatter
- Baseline anomalies that aren't threats

Igor learned what normal looks like and suppressed thousands of events that would've generated false-positive fatigue.

**Tier 3: LLM Deep Analysis (~1% of events)**

This is where it gets interesting. When Igor sees something ambiguous—a Suricata alert that could be an attack or legitimate traffic, an IDS signature from a known-bad IP, reconnaissance patterns—it escalates to LLM analysis.

Today: **hundreds of events required this level of scrutiny**. Roughly 1% of triaged traffic.

With self-hosted hardware, Igor became a 24/7 analyst capable of executing triage checklists better than I can at 3am.

## How Igor Thinks: A Real Example from Today
`81.196.247.x` (Bulgaria)  
**Target**: My honeypot, port 445

**Igor's Analysis**:
```
Message: "SMB RCE attempt to honeypot from external IP"
Recommendation: Monitor
Confidence: 80%
Rationale: "Expected attack pattern on honeypot, but verify containment"
```

Igor recognized:
1. Target is the honeypot (not production)
2. SMB attacks on honeypots are expected behavior
3. But RCE attempts warrant monitoring for campaign patterns
4. Confidence at 80%—not 100%—because assumptions can be wrong

This is **nuanced threat analysis**. Igor didn't dismiss it as noise. Didn't escalate it as critical. Tagged it for monitoring with full context.

A human analyst would make the same call. Igor made it in milliseconds, 24/7, without fatigue

## The Numbers: What Igor Actually Saves Me

**Today's Workload Reduction**:

Igor took millions of events and gave me hundreds of things worth looking at. These include:
- SMB RCE attempts (campaign tracking)
- SSH scanning patterns (attacker reconnaissance)
- NMAP OS fingerprinting (operational security)
- Database exploitation attempts (threat intelligence)

Trust But Verify: Auditability

Every Igor decision gets logged to Elasticsearch with full context:
- Original event data
- Fast-path classification or LLM analysis
- Confidence scores and rationale
- Evidence considered (threat intel, related events)
- Decision timestamps

"Why did you ignore this event?" becomes a searchable query.  
"Show me all Monitor recommendations with confidence <85%" reveals where Igor's uncertain.

This isn't a black box. Every triage decision has a paper trail.

When I review those hundreds of flagged events, I'm not just seeing alerts—I'm seeing **Igor's reasoning** a searchable query. "Show me all Monitor recommendations with confidence <85%" reveals where Igor's uncertain. This isn't a black box—every triage decision has a paper trail.


**Fast-path routing** beats running expensive LLM analysis on every TCP handshake.  
**Context awareness** (honeypot vs. production) changes everything.  
**Confidence scores matter**—80% confidence is honest, 100% on edge cases is lying.

Igor reduced my workload by **over 99%** while maintaining comprehensive coverage. I review hundreds of events instead of millions. The audit trail means I can verify any decision.


---

LeeG0010 - DoGoodCybersecurity  
"Doing Good on a Dangerous Internet"