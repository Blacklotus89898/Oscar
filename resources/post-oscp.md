# Post-OSCP: The Senior-Level Roadmap

> **Reality check:** the exam maxes out at 100 — "200%" means arriving so over-prepared that 70 is never in doubt. OSCP gets you in the door; **senior-level** is depth in a specialty + broad fluency + judgment (reporting, client handling, scoping). This page maps that climb.

## Step 0 — Bank the OSCP at "200%" first

Before chasing the next cert, make the OSCP prep itself overkill:
- **80+ boxes rooted** (not 50) with full notes — the curated [box list](../practice/box-list.md), all phases done.
- **OSCP-A + B + C** challenge labs completed, plus at least **two timed 24h simulations** passed.
- Fluency in the senior-level skills already in this repo: [web attacks](../03-web/web-attacks.md) (manual SQLi, LFI→RCE chains), [AD CS / relay / delegation](../06-active-directory/active-directory.md), [pivoting](../07-pivoting/pivoting-tunneling.md).
- Write **5 full reports** from your practice boxes — reporting is what actually separates grades of practitioner.
- Optional flex: sit **HTB CPTS** — its exam is widely regarded as harder than OSCP and is the best proof you're at "200%".

## The cert ladder (pick by the direction you want to grow)

| Cert | Focus | Why/when | Effort |
|---|---|---|---|
| **HTB CPTS** | Everything OSCP tests, harder + web depth | Best immediate next step; proves "200% OSCP" | ~2–3 mo after OSCP |
| **OffSec OSEP** | Evasion, C2, custom tooling, AD post-ex | The standard "OSCP+" technical upgrade; heavy coding | ~3–4 mo |
| **Altered Security CRTP** | AD attacks, hands-on | Cheapest credible AD depth; good precursor to CRTO | ~1–2 mo |
| **Zero-Point CRTO** | Red-team ops, C2, OPSEC, assumable breach | The red-team career cert (labs are excellent) | ~2–3 mo |
| **OffSec OSWE** | White-box web exploit dev (source audit → PoC) | The web-specialist cert; very different skillset | ~3–4 mo |
| **OSCE3** | OSEP + OSWE + OSED combined | Prestige path; only if exploit dev excites you | ~1 yr+ |

Rules of thumb: going **red team** → CRTP → CRTO → OSEP. Going **web/appsec specialist** → CPTS → OSWE (and PortSwigger Academy all the way). Going **exploit dev / research** → OSED-style work, CTFs, real CVE hunting.

## The senior skill matrix (what actually makes you senior)

| Skill | How to build it | Proof you have it |
|---|---|---|
| **Reporting & client comms** | Practice reports; write remediation advice, exec summaries | Reports clients forward without edits |
| **Manual web depth** | [PortSwigger Web Security Academy](https://portswigger.net/web-security) — **all paths** (free, better than most paid courses) | Every lab in the top-3 topic tracks; bug bounty finds |
| **AD/domain mastery** | CRTO/CRTP labs; home lab **GOAD** / **Ludus**; this repo's AD doc end-to-end | Own any GOAD-style domain from a single cred in a day |
| **Cloud & hybrid AD** | HTB cloud modules; Azure/AWS pentest courses (e.g., Altered Security CAPT) | Entra ID / IAM misconfig reviews |
| **Scripting & tooling** | Python (fast), C# (offense tradecraft), Go (tool distribution) | Tools you wrote that teammates use |
| **Evasion & OPSEC** | OSEP-style work; understand AMSI/ETW, signature vs behavior | Payloads that survive default Defender |
| **Detection awareness** | Run Wazuh/ELK + Sysmon in your lab, watch your own attacks land | You can explain your TTPs as MITRE ATT&CK sequences |
| **Automation at scale** | Nuclei templates, C2 profiles, CI for your tooling | A repeatable external-test pipeline |

## 12–24 month plan (assuming a job + ~10 hrs/week)

| Months | Focus |
|---|---|
| 0–3 | OSCP grind to "200%" (Step 0); start PortSwigger Academy in dead time |
| 3–6 | CPTS **or** first chosen cert; keep 2 boxes/week; start a home AD lab (GOAD) |
| 6–12 | Second cert (CRTO or OSWE by direction); write 2–3 blog posts on box writeups/techniques |
| 12–18 | Specialty depth + bug bounty or Pro Labs (below); aim for a talk at a local meetup/BSides |
| 18–24 | Lead-side skills: scoping, re-tests, mentoring juniors; you're operating as senior |

## Practice beyond single boxes

- **HTB Pro Labs** — multi-host enterprise ranges: *Dante* (entry), *Zephyr* (AD), *Cybernetics/Offshore* (senior). The closest thing to real engagement work.
- **CTFs** — HTB Business CTF (AD-heavy, team-based), annual events. Speed + unfamiliar tech.
- **Bug bounty** — the only unlimited supply of *legal* real targets; teaches you what automation misses and how to write findings strangers accept.
- **Home lab** — GOAD (vulnerable AD, free), Ludus (rapid attack-VM lab builds), or build your own flawed domain. Adding Sysmon + Wazuh detection makes every attack a two-sided lesson.
- **Give back** — writeups, tools, HTB/PG ratings. Reputation compounds; so does understanding (teaching a technique is how you actually learn it).

## Reading list (the senior canon)

- **PortSwigger Web Security Academy** — free; the web bible (do the learning paths, not just random labs)
- **The Hacker Recipes** — https://www.thehacker.recipes/ — the AD attack reference this repo links throughout
- **ired.team** — https://www.ired.team/ — offensive technique notes, copy-paste-able
- **HackTricks** — https://book.hacktricks.wiki/ — the enumeration/privesc encyclopedia
- **SpecterOps posts** — "Certified Pre-Owned" (AD CS), "An ACE Up the Sleeve" (ACL abuse) — the primary sources behind Certipy/BloodHound workflows
- **harmj0y's blog** (harmj0y.com) + **adsecurity.org** — Kerberos/AD internals from the people who found the attacks
- *"The Web Application Hacker's Handbook"* — dated tooling, still the best mental model of web testing
- **MITRE ATT&CK** — map everything you do to T-numbers; it's the language of the industry

## The honest senior-differentiators (no cert teaches these)

1. **You write findings a developer can fix** — exact root cause, exact remediation, business-risk framing.
2. **You know when to stop attacking** — coverage vs depth judgment, scope discipline.
3. **You're trusted alone with a client** — calls, status updates, handling "we can't patch that".
4. **You make the team faster** — tooling, templates, checklists (this repo is exactly that habit).
5. **You keep a specialty** — generalists plateau; "the AD person" / "the web person" / "the cloud person" gets the interesting work.
