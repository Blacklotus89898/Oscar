# Box Notes — <BOX NAME> (<IP>)

> Copy this file for each box. Fill it as you go — these notes should be enough to write a report and to re-own the box months later.

- **Platform:** HTB / PG / TryHackMe
- **OS:** 
- **Difficulty:** 
- **Date:** 
- **IPs / hostnames:** 

---

## 1. Recon

```
# nmap all-ports
<command + output>

# nmap deep
<command + output>
```

**Open ports:**
| Port | Service | Version | Notes |
|------|---------|---------|-------|
|  |  |  |  |

Hostnames added to /etc/hosts:

---

## 2. Enumeration (per service)

### <port/service>
```
<commands + key findings>
```

**Findings:** (usernames, versions, paths, creds, interesting files)
- 

---

## 3. Foothold

- **Vulnerability / path:** 
- **Steps:**
```
<exact commands, reproducible>
```
- **Shell as:** `<user>`
- 📸 Screenshot: foothold shell
- **local.txt:** `<flag>`  📸 (with IP)

---

## 4. Local enumeration (as <user>)

```
id / whoami /all
sudo -l  /  whoami /priv
<linpeas/winpeas highlights>
```
**Findings:**
- 

---

## 5. Privilege escalation

- **Vulnerability:** 
- **Steps:**
```
<exact commands>
```
- **Shell as:** root / SYSTEM / Administrator
- 📸 Screenshot: root shell
- **proof.txt:** `<flag>`  📸 (with IP)

---

## 6. Loot

- Hashes / keys / creds dumped:
- Creds added to my credentials log:

---

## 7. How I'd defend it

<!-- one line per step of your path: the root-cause fix + the signal that would have caught you.
     See ../12-defense/attack-defense-matrix.md -->
| Step I used | Root-cause fix | Signal that would have caught me |
|---|---|---|
| | | |

## 8. Takeaways

- **Intended path:** 
- **What I missed / what slowed me down:** 
- **New technique/command to remember:** 
