Christmas Eve. Someone's trying to log into my honeypot with my own marketing copy.

`dangerous123!` · `doing@123` · `good123` · `internet123@` 

My tagline is "Doing Good on a Dangerous Internet." Their bot scraped it and fed it into a password mutation engine.

It's such a good thing our would be hacker has never heard of an `intranet`. 

## The Attack

`77.90.185.47` hit my Cowrie honeypot with 2,963 attempts in three hours. Standard credential spray—except the wordlist included systematic permutations of my homepage keywords:

| Base Word | Variations |
|-----------|------------|
| `dangerous` | `dangerous`, `Dangerous`, `dangerous123`, `Dangerous123!`, `dangerous@123` |
| `good` | `good`, `Good`, `good123`, `Good123!`, `good@123` |
| `doing` | `doing`, `Doing`, `doing123`, `Doing123@`, `doing@123` |
| `internet` | `internet`, `Internet`, `internet123`, `Internet123!` |

These also appeared as usernames. Someone's automation scraped my page, extracted keywords, and generated every variant that might pass a complexity policy.

This works. People use their company name as password inspiration. `DangerousInternet2025!` passes most corporate policies.

## The Full Wordlist Picture

The targeted keywords were 36 of 2,963 attempts. The rest:

**Classics (641 attempts):** `password` (198x), `admin` (153x), `welcome`, `letmein`, `changeme`

**Numeric (1,699 attempts):** `123456` (328x), every sequence from `123` to `1234567890`, reversed variants

**"Complex" Passwords (233 attempts):** `P@ssw0rd` (93x—passes complexity, in every wordlist), `Pa$$w0rd`, `Admin@123`

**Service Names (155 attempts):** `postgres`, `mysql`, `elasticsearch`, `docker`, `nginx`—they know what you run

**IoT Hunting (79 attempts):** `raspberry`, `orangepi`, `ubnt`—someone maintains wordlists for embedded devices

**Keyboard Walks (536 attempts):** `qwerty` (129x), `1q2w3e4r` (77x), `wasd` (59x)—patterns, not words

## What This Means

**Recon feeds attacks.** Script kiddies run `rockyou.txt`. Mature operations build target-specific wordlists from your own content.

**Complexity requirements are theater.** `P@ssw0rd` has uppercase, lowercase, numbers, symbols. Passes every check. In every wordlist since 2010.

**Your stack is your attack surface.** `postgres123`, `elasticsearch`, `docker`—if password management policies aren't driven into your head it's easy to think length is enough.

**IoT is hunted.** `raspberry`, `ubnt`—your Pi-hole is a target.

## Hardening

- Fail2ban: auto-block after 5 failures
- No password-only auth for anything internet-facing
- SSH keys only
- MFA everywhere
- Check your passwords against common wordlists

## Takeaway

Someone's bot read "Doing Good on a Dangerous Internet" and thought those might be passwords.

Wrong about my honeypot. But somewhere, a production server runs `CompanyName123!`. A database uses `postgres:postgres`. An IoT device still has `pi:raspberry`.

Those systems don't have honeypots watching. Just consequences.

---

**IOCs:**
- `77.90.185.47` — Dec 2025
- 2,963 attempts in ~3 hours
- Wordlist: rockyou-style + target keyword mutations

---

LeeG0010 - DoGoodCybersecurity  
"Doing Good on a Dangerous Internet"

*(Yes, that's in someone's wordlist now. No, I'm not changing it.)*


**December 25, 2025**