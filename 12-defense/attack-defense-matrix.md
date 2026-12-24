# Attack → Defense Matrix

**Every technique in this repo, seen from the other side.** For each OSCP attack pattern you get
the [MITRE ATT&CK](https://attack.mitre.org/) ID, the **signal** it leaves (what a defender can
see), and the **control** that stops it or makes it noisy.

Learn both columns. Knowing what a technique leaves behind makes you a better attacker
(you know why it was blocked) and you'll write better remediation advice in the report.
Then go and check that your own lab actually raises the signal: [`purple-team-drills.md`](purple-team-drills.md).

> Rule of thumb: **prevent** what you can, **detect** the rest, and make sure each detection
> **reaches a human** (a push, not only a log line nobody reads).

---

## The kill chain at a glance

| Phase | Attacker goal | Defender's best lever |
|---|---|---|
| Recon / enumeration | Find open ports, versions, users | Small attack surface, segmentation, scan detection, decoys |
| Initial access | Web bug, default creds, public exploit | Patching, no default creds, MFA, WAF, least exposure |
| Execution / shell | Reverse shell, upload webshell | Egress filtering, app runs as low-priv user, EDR/auditd |
| Privilege escalation | sudo/SUID/service/token abuse | Least privilege, hardening baselines, patch kernel/OS |
| Credential access | Dump hashes, roast, spray, crack | Strong/long passwords, LAPS, Credential Guard, lockout, gMSA |
| Lateral movement | PtH, WinRM, SMB exec, SSH reuse | Unique local admin passwords, tiering, host firewalls, SMB signing |
| Pivoting | Tunnel into internal nets | Segmentation + **egress** rules, alert on new outbound tunnels |
| Domain dominance | DCSync, golden ticket, ADCS | Protect Tier 0, audit replication rights, fix ESC templates |

---

## 1. Recon & enumeration  ([`02-enumeration`](../02-enumeration/enumeration.md))

| Attack | ATT&CK | Signal | Control |
|---|---|---|---|
| Port/service scan (nmap) | T1046 | Many SYNs from one source to many ports in seconds; IDS rule hits (Suricata ET SCAN) | Default-deny firewall, expose only what's needed, IDS on the firewall, decoy/canary hosts that alert on *any* touch |
| Version / banner grab | T1595.002 | Requests with odd user agents, NSE probes in service logs | Hide versions (`ServerTokens Prod`, `server_tokens off`), patch so the version doesn't matter |
| Web content brute force (ffuf/gobuster) | T1595.003 | Bursts of 404s from one IP in the access log | Rate limiting, WAF, fail2ban on 404 bursts, no backup/`.git`/dev files in webroot |
| SMB null / guest session | T1135 | Anonymous logons (Windows 4624, logon type 3, `ANONYMOUS LOGON`) | `RestrictAnonymous`, disable guest, SMBv1 off, no "Everyone" shares |
| SNMP public community | T1602 | SNMP queries from unknown hosts | SNMPv3 only, or off; never `public`/`private` |
| LDAP anonymous bind / user enum | T1087.002 | Anonymous LDAP binds, Kerberos 4768 with many unknown users (kerbrute) | Deny anonymous LDAP, alert on many 4768 failures (`0x6` = unknown user) |
| DNS zone transfer | T1590.002 | AXFR queries in DNS logs | Allow AXFR only to secondaries |
| NFS exports | T1135 | `showmount` / mount from unknown hosts | Export to specific hosts only, keep `root_squash`, never `no_root_squash` |

## 2. Web  ([`03-web`](../03-web/web-attacks.md))

| Attack | ATT&CK | Signal | Control |
|---|---|---|---|
| SQL injection | T1190 | `'`, `UNION SELECT`, `SLEEP(`, `--` in params; DB errors in logs | **Parameterized queries** (the real fix), least-privilege DB user (no `FILE`, no `xp_cmdshell`), WAF as a backup only |
| LFI / path traversal | T1190 | `../`, `php://filter`, `/etc/passwd` in request URIs | Allow-list of file names, `open_basedir`, `allow_url_include=Off` |
| Log poisoning → RCE | T1190 | PHP code in User-Agent / auth.log usernames | Fix the LFI; logs not readable by the web user |
| File upload → webshell | T1505.003 | New `.php`/`.aspx` in upload dirs; web user spawning `sh`/`cmd` | Store uploads outside webroot, rename, check content not extension, no execute on upload dir |
| Command injection | T1059 | `;`, `` ` ``, `$(` in params; web server process spawning shells | Never pass input to a shell; use exec arrays; low-priv service account |
| SSRF | T1190 | Web app requesting `127.0.0.1`, `169.254.169.254`, internal ranges | Allow-list outbound targets, block metadata IPs, egress rules for the app |
| Deserialization / SSTI / XXE | T1190 | Stack traces, template syntax `{{7*7}}`, `<!ENTITY` in bodies | Don't deserialize untrusted data, sandbox templates, disable external entities |
| Default creds (Tomcat, Jenkins, CMS) | T1078.001 | Successful admin login from a new IP | Change every default on day 1, admin panels not on the public interface, MFA |
| Known CVE (searchsploit hit) | T1190 | IDS signature for the exploit, crashes | Patch; subscribe to the vendor's security advisories; inventory what you run |

## 3. Shells & transfers  ([`04-exploitation`](../04-exploitation/shells-and-transfers.md))

| Attack | ATT&CK | Signal | Control |
|---|---|---|---|
| Reverse shell | T1059 | Server opening an *outbound* connection to an unknown IP on 4444/443/80 | **Egress filtering**: servers may only reach what they need (update mirrors, DNS). This one rule kills most reverse shells |
| Bind shell | T1059 | New listening port on a host | Host firewall default-deny inbound; alert on new listeners |
| File download (wget/curl/certutil/iwr) | T1105 | `certutil -urlcache`, `iwr` in PowerShell logs (4104); web user running wget | Egress filtering, PowerShell script block logging, AppLocker/WDAC |
| msfvenom payloads | T1204 | AV/EDR hit, unsigned binary in temp dirs | Defender/EDR on, ASR rules, no write+execute in temp for services |

## 4. Linux privesc  ([`05-privesc/linux`](../05-privesc/linux-privesc.md))

| Attack | ATT&CK | Signal | Control |
|---|---|---|---|
| `sudo -l` → GTFOBins | T1548.003 | `sudo` entries in auth.log for vim/find/tar/etc. | sudo only for exact commands with full paths, no wildcards, no editors/interpreters |
| SUID binary abuse | T1548.001 | Execution of rare SUID binaries | Audit `find / -perm -4000` against a baseline; remove SUID you don't need |
| Capabilities (`cap_setuid` on python) | T1548 | — | Audit `getcap -r /`; never give setuid caps to interpreters |
| Writable cron script / PATH hijack | T1053.003 | Changes to scripts run by root (auditd watch) | Root's scripts owned by root, mode 0755 or tighter; absolute paths in cron |
| Kernel exploit | T1068 | Crashes, odd `dmesg`, new root processes | Patch the kernel; unattended upgrades; reboot after |
| Creds in files / history | T1552.001 | — | Secrets in a vault, not in `.bash_history`, configs or scripts; `HISTCONTROL=ignorespace` |
| Docker / lxd group | T1611 | `docker run -v /:/mnt` | Docker group = root; don't add users; rootless containers |
| NFS `no_root_squash` | T1548 | SUID files appearing on the share | `root_squash` always |

**Detection backbone on Linux:** `auditd` rules on `execve` by root from web users, writes to
`/etc/passwd`, `/etc/sudoers`, `/etc/cron*`, plus SSH logins pushed to you.

## 5. Windows privesc  ([`05-privesc/windows`](../05-privesc/windows-privesc.md))

| Attack | ATT&CK | Signal | Control |
|---|---|---|---|
| SeImpersonate → Potato | T1134.001 | Service account spawning `SYSTEM` cmd | Service accounts as virtual/gMSA accounts; patch; EDR |
| Unquoted service path / weak service perms | T1574.009 / .010 | New exe in `C:\Program Files\` roots; service config change (7040) | Quote paths, only admins can write service dirs and change service config |
| AlwaysInstallElevated | T1548.002 | msiexec by a normal user installing as SYSTEM | Keep both registry keys off |
| Stored creds (Unattend.xml, registry autologon, `cmdkey`) | T1552 | — | Delete unattend files after build, no autologon, LAPS for local admin |
| DLL hijack | T1574.001 | DLL loaded from a user-writable dir (Sysmon 7) | No user-writable dirs in system PATH |
| Scheduled task abuse | T1053.005 | New task (4698) | Tasks run from admin-only folders |

## 6. Active Directory  ([`06-active-directory`](../06-active-directory/active-directory.md))

| Attack | ATT&CK | Signal (Windows event IDs) | Control |
|---|---|---|---|
| BloodHound / LDAP collection | T1087.002 | Heavy LDAP queries from one host; SAMR enumeration of sessions | Restrict SAMR (`RestrictRemoteSAM`), honeypot users with juicy attributes |
| Password spraying | T1110.003 | Many **4625**/**4771** across many users, one source | Long passphrases, Smart lockout, MFA, ban common passwords |
| Kerberoasting | T1558.003 | **4769** with ticket encryption `0x17` (RC4) for service accounts | gMSA for services, 25+ char service passwords, AES only (disable RC4), honey SPN account that alerts |
| AS-REP roasting | T1558.004 | **4768** with pre-auth type `0` | Never set "Do not require Kerberos preauthentication" |
| LSASS dump (mimikatz) | T1003.001 | Sysmon **10** access to `lsass.exe`; Defender alert | Credential Guard, RunAsPPL for LSASS, no Domain Admins logging into workstations |
| SAM / LSA secrets dump | T1003.002 | `reg save HKLM\SAM`, remote registry use | LAPS (unique local admin per host), restrict remote registry |
| GPP passwords | T1552.006 | Reads of `Groups.xml` in SYSVOL | Delete any `cpassword` from SYSVOL (MS14-025) |
| Pass-the-Hash | T1550.002 | **4624** type 3, NTLM, from an unusual host | LAPS, disable NTLM where possible, Protected Users group, tiered admin |
| PsExec / SMBexec / WMIexec | T1021.002 / T1047 | **7045** new service; `WmiPrvSE` spawning `cmd` | Host firewall: admin ports only from admin jump hosts |
| WinRM / evil-winrm | T1021.006 | **4624** type 3 + `wsmprovhost.exe` | WinRM only from admin hosts; limit "Remote Management Users" |
| ACL abuse (GenericAll, ForceChangePassword) | T1222 / T1098 | **4738** user changed, **4724** password reset, **5136** object modified | Audit ACLs with BloodHound *as the defender*; remove stale delegations |
| RBCD | T1134 | **4741** computer account created; `msDS-AllowedToActOnBehalfOfOtherIdentity` change (5136) | `MachineAccountQuota = 0`, alert on 5136 for that attribute |
| Unconstrained delegation + coercion | T1187 | TGTs for DCs arriving at non-DC hosts; spooler RPC calls | No unconstrained delegation outside DCs; Print Spooler off on DCs; sensitive accounts "cannot be delegated" |
| NTLM relay (ntlmrelayx) | T1557.001 | Auth for one host arriving from another IP | **SMB signing required** everywhere, LDAP signing + channel binding, EPA on ADCS web enrollment |
| LLMNR/NBT-NS poisoning (Responder) | T1557.001 | LLMNR/NBNS responses from a non-DNS host | Disable LLMNR (GPO) and NetBIOS over TCP/IP; WPAD entry in DNS |
| mitm6 | T1557 | Rogue DHCPv6 replies | Block DHCPv6 from non-routers, or disable IPv6 properly on the clients |
| AD CS ESC1–ESC8 | T1649 | **4886/4887** cert requests with a SAN different from the requester | Audit templates (Certipy `find -vulnerable` as defender), remove `ENROLLEE_SUPPLIES_SUBJECT`, manager approval, EPA on web enrollment |
| LAPS / gMSA read | T1555 | **4662** reads of `ms-Mcs-AdmPwd` / `msDS-ManagedPassword` | Only tier admins may read; audit the readers |
| DCSync | T1003.006 | **4662** with replication GUIDs `1131f6aa-…` / `1131f6ad-…` from a non-DC | Only DCs hold replication rights; alert on 4662 replication by non-DC accounts |
| Golden / silver ticket | T1558.001 / .002 | TGS without a matching TGT, odd ticket lifetimes | Reset `krbtgt` **twice** after a compromise; protect Tier 0 |

## 7. Pivoting  ([`07-pivoting`](../07-pivoting/pivoting-tunneling.md))

| Attack | ATT&CK | Signal | Control |
|---|---|---|---|
| SSH local/remote/dynamic forward | T1572 | Long-lived SSH sessions with high traffic; `-R` binds | `AllowTcpForwarding no`, `GatewayPorts no`, `PermitTunnel no` for normal users |
| Chisel / Ligolo-ng | T1572 / T1090 | New binary + long outbound TLS/HTTP session from a server; TUN interface created | Egress filtering, alert on new outbound destinations from servers |
| Proxychains through a foothold | T1090 | One internal host suddenly talking to every subnet | **Segmentation**: a web server's VLAN cannot reach the management VLAN at all |

## 8. Password attacks  ([`08-password-attacks`](../08-password-attacks/password-attacks.md))

| Attack | ATT&CK | Signal | Control |
|---|---|---|---|
| Online brute force (hydra) | T1110.001 | Burst of failed logins (SSH, HTTP, RDP) | Keys only for SSH, fail2ban/CrowdSec, MFA, no exposed RDP |
| Offline cracking (hashcat) | T1110.002 | — (happens on the attacker's box) | Long passphrases, slow hashes (bcrypt/argon2), no reuse |
| Credential reuse | T1078 | Same account logging into many hosts | Unique passwords + a password manager; unique local admin (LAPS) |
| Hash capture (Responder) | T1557 | see AD § LLMNR | Disable LLMNR/NBT-NS, SMB signing |

## 9. Buffer overflow  ([`10-buffer-overflow`](../10-buffer-overflow/buffer-overflow.md))

| Attack | ATT&CK | Signal | Control |
|---|---|---|---|
| Stack overflow → EIP control | T1203 | Service crashes (Windows Error Reporting, segfaults in dmesg) | Compile with ASLR, DEP/NX, stack canaries, CFG; memory-safe languages; patch |

---

## Writing the remediation in your report

For each finding, give the **root cause fix** first, then defense in depth:

> **Finding:** SQL injection in `/login.php` → RCE as `www-data`.
> **Fix:** Use parameterized queries for all database access.
> **Defense in depth:** run the DB user without `FILE` privilege; block outbound connections from the web server; alert on the web user spawning a shell.

See [`09-reporting/report-template.md`](../09-reporting/report-template.md).
