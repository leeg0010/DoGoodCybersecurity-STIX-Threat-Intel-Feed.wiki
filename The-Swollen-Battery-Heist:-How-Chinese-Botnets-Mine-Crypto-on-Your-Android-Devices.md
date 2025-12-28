This morning my honeypot caught a Chinese IP executing a perfect 20-step Android exploitation sequence. Over 30 minutes, I watched them perform four complete infection cycles—each identical, each methodical, each ending with cryptocurrency mining malware running silently on what they thought was someone's smart TV.

This isn't breaking news—UFO Miner has been around since 2019, and it's just one of several botnets currently hammering exposed ADB ports. My honeypot saw at least three separate campaigns this week, each with distinct infrastructure. But watching industrial-scale device hijacking happen in real time never gets old. The target? Millions of Android devices with one critical misconfiguration: Android Debug Bridge (ADB) exposed to the internet.

## Who: One Chinese Botnet Among Many

**The UFO Miner campaign** uses four Chinese IPs rotating daily, each executing identical attack sequences:
- `223.108.211.86` — The IP I caught today
- `113.248.233.70` — Active Dec 24
- `218.205.95.163` — Active Dec 25  
- `222.184.228.2` — Active Dec 26

**One IP per day.** Like clockwork. Automated infrastructure rotation to avoid IP-based blocking. Each performs the exact same 20-command sequence, then hands off to the next.

This is just one operation. My honeypot also logged separate campaigns from Netherlands-based infrastructure (`94.154.35.154`) and other US servers (`31.97.147.189`, `143.20.185.78`)—each pushing different malware families. ADB port 5555 is an ecosystem-level problem with multiple unrelated actors converging on the same attack surface.

The malware distribution infrastructure reveals the operation's scale:
- **C2 Server**: `130.12.180.127` (United States) — Hosting `c.sh` and `w.sh` loader scripts
- **Payload Server**: `192.227.152.84` (United States) — Distributing ARM7 binaries

I've been watching both servers for 5+ days now, serving malware to multiple honeypot types (Cowrie SSH, Dionaea, ADBHoney). Suricata logged over 130 alerts—file downloads, HTTP requests, suspicious flows. The usual signatures of "someone's definitely up to something."

They're using US-based infrastructure to distribute Chinese malware. Plausible deniability meets operational security. Smart.

## What: The UFO Miner APK

**Package**: `com.ufo.miner` | **Vector**: Exposed ADB (port 5555) | **Payload**: Crypto miner | **Persistence**: Trinity root exploit

UFO Miner isn't new—security researchers have tracked it since 2019. What makes *this particular campaign* notable is the professional infrastructure management: daily IP rotation, geographically distributed C2 servers, perfect timing between infection cycles. This is a revenue-generating operation, not script kiddies.

## Where: Your Living Room

The target profile: Android devices with port 5555 open, no authentication, ARM7 architecture. Shodan shows ~40,000 devices accessible right now.

**What's getting compromised:**
1. **Android TV boxes** — $40 streaming devices shipped with ADB enabled
2. **IP cameras** — Wyze, Xiaomi, Hikvision running Android
3. **Development devices** — Test phones with `adb tcpip 5555` never disabled
4. **Smart home hubs & digital signage**

Swollen batteries and overheating? Might not be the hardware.

## When: Every 90 Seconds, Forever

The attack follows a precise 5-phase cycle:

**Phase 1: Recon** — `pm path com.ufo.miner` (check if already infected)

**Phase 2: Install** — Install APK, delete installer, launch miner in background
```bash
pm install /data/local/tmp/ufo.apk
rm -f /data/local/tmp/ufo.apk
am start -n com.ufo.miner/com.example.test.MainActivity
```

**Phase 3: Verify** — `ps | grep trinity` (check if rootkit is running)

**Phase 4: Cleanup** — `rm -rf /data/local/tmp/*` (wipe artifacts)

**Phase 5: Persist** — Deploy Trinity rootkit with privilege escalation
```bash
chmod 0755 /data/local/tmp/nohup /data/local/tmp/trinity
/data/local/tmp/nohup su -c /data/local/tmp/trinity
```

Then repeat. Every 90 seconds.

## Why: Follow the Money

1. **Revenue**: 40,000 devices mining 24/7 = real income
2. **Persistence**: Rooted devices = long-term assets printing money
3. **Flexibility**: Can be repurposed as DDoS nodes, spam relays, proxies
4. **Stealth**: Victims blame cheap hardware for overheating

The Trinity rootkit provides ownership. Once rooted, attackers can intercept traffic, pivot to local networks, or join devices to larger botnets. Mining is just the current monetization strategy.

---

## From Honeypot to SOC: Turning Observations into Defenses

Okay, cool attack captured. Now what? Let's talk about turning honeypot observations into actual defenses.

### The Honeypot-to-SOC Pipeline

```
┌─────────────┐      ┌──────────────┐      ┌─────────────┐      ┌─────────────┐
│  Honeypot   │─────▶│ Elastic SIEM │─────▶│ Threat Intel│─────▶│ Production  │
│   Sensors   │      │  (Normalize) │      │  Enrichment │      │   Blocking  │
└─────────────┘      └──────────────┘      └─────────────┘      └─────────────┘
       │                     │                      │                    │
       │                     ▼                      ▼                    ▼
       │              ┌──────────────┐      ┌─────────────┐      ┌─────────────┐
       └─────────────▶│ IOC Database │      │ Scoring &   │      │ EDR/Firewall│
                      │  (Malware,   │      │ Correlation │      │   Updates   │
                      │   C2, IPs)   │      │             │      │             │
                      └──────────────┘      └─────────────┘      └─────────────┘
```

### Step 1: Automated IOC Extraction

From this morning's UFO Miner campaign, my automation pulled:

**Network IOCs:**
- `130.12.180.127` — Malware distribution server (c.sh, w.sh)
- `192.227.152.84` — ARM binary payload server
- `223.108.211.86` → `222.184.228.2` → `218.205.95.163` → `113.248.233.70` — Rotating botnet IPs

**File IOCs:**
- `com.ufo.miner` — APK package name
- `/data/local/tmp/trinity` — Rootkit binary path
- `/data/local/tmp/nohup` — Persistence wrapper
- `c.sh`, `w.sh` — Loader scripts
- `sdxkzX_UXA229x.arm7` — ARM payload filename

**Behavioral IOCs:**
- ADB connections to port 5555 from external IPs
- `pm install` commands from `/data/local/tmp/`
- Trinity process spawning via `nohup su -c`
- 90-second command intervals (timing signature)

In my SOC automation framework, this extraction happens **automatically**:

### Step 2: Threat Intelligence Enrichment

Raw IOCs need context. For `130.12.180.127`, enrichment checks timeline, activity count, reputation (VirusTotal, AbuseIPDB, Shodan), associated malware, and MITRE ATT&CK mapping.

This answers: Is this known? How widespread? What infrastructure? What impact?

### Step 3: Production Environment Hunting

Take honeypot IOCs and hunt in production:

**Network**: Check firewall, proxy, and DNS logs for C2 connections  
**Process**: Find ADB or package management activity outside dev environments  
**Packages**: Query MDM for suspicious APKs  
**Resources**: Hunt for sustained high CPU from unexpected processes  

Key: **correlation**. High CPU + C2 connections + ADB = compromised.

### Step 4: Automated Response Actions

Speed matters. Use tiered response:

**Tier 1 (milliseconds)**: Auto-block malicious IPs at firewall, deploy DNS sinkholes, EDR hash blocks

**Tier 2 (seconds)**: Quarantine hosts talking to C2, wipe compromised Android devices, force password resets

**Tier 3 (minutes)**: Human analysts validate decisions, investigate root cause, apply judgment

Graduated response: automation handles obvious threats, humans handle nuance.

---

## The Bigger Picture: Honeypots as Strategic Assets

One IP executing 20 commands revealed: 4 rotating botnet IPs, 2 C2 servers, precise timing, malware family ID, infrastructure obfuscation, and full TTP mapping. That's actionable threat intelligence.

A well-integrated honeypot provides zero-day detection, adversary profiling, IOC validation, and IR training. Organizations spend millions on threat feeds—a single honeypot catches what's actually targeting YOU.

The UFO Miner campaign is just today's example. Tomorrow brings new exploits, different botnets, APT reconnaissance.

Your honeypot will see it first. Are you listening?

---

**IOCs from this analysis:**

**Network Infrastructure:**
- `130.12.180.127` — Malware distribution (c.sh, w.sh)
- `192.227.152.84` — ARM binary payload server
- `223.108.211.86` — Botnet operator (Dec 27)
- `113.248.233.70` — Botnet operator (Dec 24)
- `218.205.95.163` — Botnet operator (Dec 25)
- `222.184.228.2` — Botnet operator (Dec 26)

**File Indicators:**
- APK: `com.ufo.miner`
- Binary: `/data/local/tmp/trinity`
- Scripts: `c.sh`, `w.sh`, `sdxkzX_UXA229x.arm7`

**Behavioral Indicators:**
- ADB connections to port 5555 from external IPs
- `pm install /data/local/tmp/*.apk`
- `am start -n com.ufo.miner/*`
- `ps | grep trinity`
- `chmod 0755 /data/local/tmp/trinity`
- `/data/local/tmp/nohup su -c /data/local/tmp/trinity`

**MITRE ATT&CK:**
- T1059.004 — Command and Scripting Interpreter: Unix Shell
- T1496 — Resource Hijacking
- T1543.001 — Create or Modify System Process: Launch Agent
- T1070.004 — Indicator Removal: File Deletion

---

LeeG0010 — DoGoodCybersecurity  
"Doing Good on a Dangerous Internet"
