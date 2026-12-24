# Purple-Team Drills — attack your own lab, check the alerts

Purple teaming means **you play both sides**. You run an OSCP technique, then check whether
your defenses saw it. Each drill trains an exam skill *and* tests a control from
[`homelab-hardening.md`](homelab-hardening.md).

> **Only against machines you own, inside your isolated attack lab** (Kali + targets in a
> zone with no route to the rest of your network). To test a sensor that lives outside the lab,
> trigger it from your own trusted device with the least noisy action that proves it works
> (one connection to the canary, one wrong password), never with exploits against production.

## Lab targets (free, legal, self-hosted)

| Target | Practices | Notes |
|---|---|---|
| Metasploitable 2/3 | enumeration, old services, Linux/Windows privesc | Deliberately vulnerable. Never on a routed network |
| DVWA / OWASP Juice Shop | SQLi, XSS, upload, command injection | Small containers, low RAM |
| VulnHub VMs | full boxes end to end | Import into the lab zone only |
| GOAD (Game of Active Directory) / a 1-DC lab | Kerberoast, AS-REP, relay, ADCS, DCSync | Full GOAD needs a lot of RAM; the light/mini variants or one DC + one client also work |
| A copy of your own stack | your real configs, attacked safely | Best value: you find your own misconfigs |

## How to run a drill

1. Write down **what you expect to see** before you start (which alert, where, how fast).
2. Run the attack from the lab Kali. Log the command and time (oscar does this for you).
3. Check: did the signal appear? Did a push arrive? How long did it take?
4. Record the result in the table at the bottom. If it failed, that's a finding: fix the control and run the drill again.

---

## Drills

### D1 · Port scan → IDS / canary  *(02-enumeration)*
- **Do:** `nmap -sS -p- --min-rate 1000` a lab target, then `nmap -sV -sC` the open ports.
- **Expect:** IDS scan alert on the firewall; a lab canary pushes on first touch.
- **Then:** `-T2` and `--scan-delay 1s`. Does the IDS still see it? This teaches you how stealth trades against exam time.

### D2 · Web brute force → rate limit  *(02/03-web)*
- **Do:** `ffuf -w raft-medium-directories.txt -u http://target/FUZZ`
- **Expect:** 404 burst visible in the access log; fail2ban/CrowdSec bans you if configured.
- **Learn:** where to read the log on the target, and what one rule would have blocked you.

### D3 · SQLi → WAF + least-privilege DB  *(03-web)*
- **Do:** manual UNION SQLi on DVWA, then try `INTO OUTFILE` for a webshell.
- **Expect:** the payload in the access log; with a low-priv DB user, `OUTFILE` fails.
- **Fix to try:** give the DB user no `FILE` privilege and rerun. The SQLi still works but the RCE path is gone. That's defense in depth.

### D4 · Reverse shell → egress filter  *(04-exploitation)*
- **Do:** from a foothold, call back to Kali on 4444, then 443, then 53.
- **Expect:** with lab egress rules (target may only reach its gateway), all three fail and the firewall logs the blocked attempts.
- **Learn:** why "try 443/53" works on the exam, and why egress rules kill it at home.

### D5 · Linux privesc → auditd  *(05-privesc/linux)*
- **Setup:** on a lab target, add a sudo rule for `find` and an auditd rule: `-a always,exit -F arch=b64 -S execve -F euid=0 -F auid>=1000 -k root_exec`
- **Do:** escalate via GTFOBins `find`.
- **Expect:** `ausearch -k root_exec` shows the root shell spawned by the user. Ship it to your alert channel.

### D6 · SSH brute force → login alerts  *(08-password-attacks)*
- **Do:** `hydra -l testuser -P small.txt ssh://target` against a lab host with passwords enabled.
- **Expect:** failed-login alert / fail2ban ban. Then switch to keys only and run it again: hydra gets nothing.

### D7 · SSH / Chisel / Ligolo pivot → segmentation  *(07-pivoting)*
- **Setup:** two lab targets in two lab sub-zones; only A can reach B.
- **Do:** from A, pivot to B with `ssh -D`, then Ligolo-ng.
- **Expect:** with `AllowTcpForwarding no` the SSH pivot fails; the firewall logs A→B attempts on ports outside the allow-list.

### D8 · Responder / LLMNR → disable it  *(06-AD, 08)*
- **Do:** run Responder in analyze mode (`-A`) first, then poisoning, on the lab AD segment; browse to a typo share from the lab client.
- **Expect:** a hash captured while LLMNR is on. Disable LLMNR + NBT-NS by GPO and repeat: nothing to capture.

### D9 · Kerberoast / AS-REP → event IDs  *(06-AD)*
- **Do:** `GetUserSPNs.py -request` and `GetNPUsers.py` against the lab DC.
- **Expect:** **4769** with encryption `0x17`, **4768** with pre-auth type `0` in the DC's Security log.
- **Fix to try:** AES-only on the service account + a 25-character password; set preauth back on. Roasting returns nothing crackable.

### D10 · NTLM relay → SMB signing  *(06-AD)*
- **Do:** `nxc smb <lab-range> --gen-relay-list relay.txt`, then `ntlmrelayx.py -tf relay.txt` + a coercion.
- **Expect:** relay works while signing isn't required. Require signing (GPO) and repeat: the relay list comes back empty.

### D11 · DCSync → 4662 alert  *(06-AD)*
- **Do:** as a lab DA, `secretsdump.py -just-dc-user krbtgt`.
- **Expect:** **4662** with the replication GUIDs from a non-DC IP. If you don't see it, turn on "Audit Directory Service Access" and repeat.

### D12 · Canary credential  *(all phases)*
- **Setup:** plant a fake `backup-admin` credential in a file on a lab share and a canary token in a lab home dir.
- **Do:** loot the share the way you would on a box, then use the creds.
- **Expect:** the push arrives **before** you get anywhere with them. This shows why you check what you loot before you spray it on the exam.

---

## Results log

Copy one row per run. A ❌ is a finding to fix and rerun.

| Date | Drill | Expected signal | Seen? | Time to alert | Fix applied |
|---|---|---|---|---|---|
| | D1 | IDS scan alert + canary push | | | |

## 4-week "both sides" loop

Fits next to [`practice/study-plan.md`](../practice/study-plan.md): one attack topic + its defense per week.

| Week | Attack (OSCP) | Defend (lab) | Drills |
|---|---|---|---|
| 1 | Enumeration + web | IDS, rate limit, low-priv DB | D1, D2, D3 |
| 2 | Shells + Linux privesc | Egress filter, auditd, sudo hygiene | D4, D5, D6 |
| 3 | Pivoting + passwords | Segmentation, SSH hardening | D6, D7, D12 |
| 4 | Active Directory | LLMNR off, SMB signing, AES-only, event IDs | D8–D11 |

When you finish a box, add a **"How I'd defend it"** line to its note
([`practice/box-note-template.md`](../practice/box-note-template.md)). It's the best way to make the matrix stick.
