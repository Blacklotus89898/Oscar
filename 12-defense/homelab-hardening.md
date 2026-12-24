# Homelab Hardening — defend against the OSCP playbook

The [matrix](attack-defense-matrix.md) shows what each attack leaves behind. This page turns
it into a **prioritized checklist** for a typical self-hosted lab: a firewall (OPNsense/pfSense),
a hypervisor (Proxmox), containers (Docker / k3s), DNS filtering (Pi-hole/AdGuard), an
identity provider (authentik/Keycloak), Linux servers, and a few Windows/SMB machines.

Work **top to bottom**. The first tier blocks most of what an OSCP-level attacker does. Every
check is defensive and read-only unless it says *change*. Run checks only on machines you own.

> **Assume breach.** One service will fall someday. What matters is how far an attacker
> gets from there (segmentation, least privilege, unique creds) and how fast you hear about it
> (alerts that reach your phone).

---

## Tier 1 — stops the most attacks

### 1. Nothing exposed that doesn't need to be
OSCP footholds start with an open port. Your outside surface should be **one VPN port** (WireGuard)
plus anything you have *chosen* to publish.

- [ ] From **outside** your network (phone hotspot), scan your public IP: only intended ports open
- [ ] No admin UIs reachable from the internet: hypervisor, firewall, router, NAS, k8s dashboard, DNS admin
- [ ] Router UPnP **off** (it lets any device open ports)
- [ ] Every published app goes through a reverse proxy with TLS and, ideally, SSO in front of it

```bash
# from outside, against your own public IP only
nmap -Pn -p- --min-rate 2000 <your-public-ip>
```

### 2. No default or reused credentials
Default creds were the foothold on a big share of easy boxes (Tomcat, Jenkins, routers, cameras).

- [ ] Every appliance/app default password changed (router, firewall, hypervisor, NAS, printers, IoT)
- [ ] Password manager; every account unique; long passphrases
- [ ] MFA on the identity provider, the hypervisor, the firewall and any internet-facing app
- [ ] No secrets in git, shell history, compose files or `.env` committed anywhere: use a secret store / sealed secrets

```bash
# find secrets you may have committed (run in your own repos)
gitleaks detect --source . --redact
```

### 3. Patch
Public-exploit footholds (searchsploit hits) only work on old versions.

- [ ] Automatic security updates on Linux hosts (`unattended-upgrades` / `dnf-automatic`)
- [ ] Hypervisor, firewall and NAS on current releases; firmware updated
- [ ] Container images pinned **and** updated (Renovate/Dependabot or a weekly bump)
- [ ] An inventory of what you run + a feed of its advisories

### 4. SSH done right
SSH is the remote door into every Linux box (hydra, credential reuse, tunnels).

- [ ] Keys only: `PasswordAuthentication no`, `KbdInteractiveAuthentication no`
- [ ] `PermitRootLogin no` (or `prohibit-password` on hypervisors that need it)
- [ ] `AllowUsers` / `AllowGroups` lists the real users
- [ ] `AllowTcpForwarding no` and `PermitTunnel no` where nobody needs tunnels (kills SSH pivoting)
- [ ] Key passphrases + agent; no private keys left on servers

```bash
sudo sshd -T | grep -Ei 'passwordauth|permitroot|allowtcpforward|permittunnel|allowusers|kbdinteractive'
```

---

## Tier 2 — limits how far an attacker gets

### 5. Segmentation (VLANs + firewall rules)
Pivoting ([`07-pivoting`](../07-pivoting/pivoting-tunneling.md)) only works if the compromised host can reach the next one.

| Zone | Contains | May reach |
|---|---|---|
| Management | hypervisor, firewall, switch UIs | only from your admin device |
| Servers | apps, k8s nodes | DNS, update mirrors, each other only as needed |
| Trusted clients | your PCs/phones | servers on published ports, management from the admin device |
| IoT / guests | TVs, cameras, guests | internet only |
| **Attack lab** | Kali + vulnerable targets | **nothing else**; no route to any other zone |

- [ ] Default-deny between zones; allow rules are specific (source, dest, port)
- [ ] Management interfaces bound to the management zone only
- [ ] The attack lab is isolated and you have **tested** the isolation from inside it

### 6. Egress filtering
The single best defense against reverse shells, downloads and Chisel/Ligolo tunnels
([`04-exploitation`](../04-exploitation/shells-and-transfers.md)).

- [ ] Servers may go out only to DNS (your resolver), NTP, update mirrors and specific APIs
- [ ] All DNS forced through your resolver (block outbound 53/853 from everything else; block known DoH endpoints)
- [ ] Alerts on new outbound destinations from servers (firewall logs / IDS)

### 7. Least privilege on hosts and containers
Limits privesc ([`05-privesc`](../05-privesc/linux-privesc.md)).

- [ ] Services run as dedicated non-root users
- [ ] Nobody in the `docker` group who isn't root anyway; Docker socket never mounted into containers you don't fully trust
- [ ] Containers: `runAsNonRoot`, `readOnlyRootFilesystem`, drop all capabilities, no `privileged`, no `hostPath: /`
- [ ] Kubernetes: RBAC minimal, no cluster-admin service accounts for apps, NetworkPolicies default-deny
- [ ] `sudo` rules exact (full paths, no wildcards, no editors/interpreters)

```bash
# local privesc audit of your own host: what would LinPEAS find?
find / -perm -4000 -type f 2>/dev/null     # compare against a known-good baseline
getcap -r / 2>/dev/null
sudo -l -U <user>
# k8s: who can do what
kubectl auth can-i --list --as=system:serviceaccount:<ns>:<sa>
kubectl get pods -A -o json | jq -r '.items[] | select(.spec.containers[].securityContext.privileged==true) | .metadata.namespace+"/"+.metadata.name'
```

### 8. Windows / SMB machines
The AD half of the exam abuses Windows defaults ([`06-active-directory`](../06-active-directory/active-directory.md)).

- [ ] SMBv1 **off**; SMB signing **required**
- [ ] No guest / Everyone shares; shares need an account
- [ ] LLMNR and NetBIOS over TCP/IP **off** (stops Responder)
- [ ] Defender + tamper protection on; ASR rules on
- [ ] Unique local admin password per machine (Windows LAPS if you run a domain)
- [ ] RDP not exposed; if needed, only over VPN with NLA
- [ ] PowerShell script block logging on (event 4104)

```powershell
Get-SmbServerConfiguration | Select EnableSMB1Protocol,RequireSecuritySignature
Get-SmbShare | Get-SmbShareAccess
Get-MpComputerStatus | Select RealTimeProtectionEnabled,IsTamperProtected
```

---

## Tier 3 — hear about it fast

An alert nobody reads is the same as no alert. Route everything below to a push channel (ntfy, Gotify, Matrix, email).

| Signal | Tool | Catches |
|---|---|---|
| Any connection to a fake service | Canary / decoy (OpenCanary, Thinkst canarytokens) | Scans, lateral movement, curious insiders. Very few false alarms |
| Unknown device on the LAN / ARP spoofing | ARP watcher (arpwatch, own script) | Rogue devices, MITM (Responder, mitm6, bettercap) |
| Lookups of malicious / suspicious domains | DNS resolver logs + blocklists | Malware, C2, phishing clicks |
| Failed / new-device logins | IdP events, `auth.log`, hypervisor login log | Spraying, brute force, stolen creds |
| Network attacks in transit | IDS on the firewall (Suricata with ET Open) | Scans, exploit attempts, known C2 traffic |
| Odd process / file activity | `auditd`, Falco (k8s), Sysmon (Windows) | Webshells spawning shells, privesc, tampering |
| Outbound to new destinations | Firewall logs | Reverse shells, tunnels, exfil |

- [ ] Each row above either exists or you've decided it's not worth the resources
- [ ] You've **triggered** each one on purpose and got the push: [`purple-team-drills.md`](purple-team-drills.md)
- [ ] Logs leave the host (central log store) so an attacker with root can't just delete them
- [ ] Hypervisor/firewall logins alert too, not only the apps

### Honey credentials (cheap, high signal)
Plant a fake credential where an attacker would look (a `passwords.txt` on a share, an AWS
canarytoken in a home dir, a fake SPN user in AD). Anyone using it is an attacker by definition.

---

## Tier 4 — recover

- [ ] Backups follow **3-2-1**, with one copy **offline or immutable** (ransomware deletes reachable backups)
- [ ] You have restored from a backup at least once
- [ ] A written "device compromised" runbook: isolate (pull from network/VLAN), preserve logs, rotate creds, rebuild from known-good, then find the root cause
- [ ] Credential rotation is scripted, so you'll actually do it after an incident

---

## Quarterly self-review (15 minutes)

1. External scan of your public IP: anything new?
2. Internal scan of each zone from the attack lab: can the lab reach anything? (It shouldn't.)
3. Review firewall allow rules: delete what's no longer needed.
4. Review accounts and tokens: remove unused, rotate old.
5. Pick 2 drills from [`purple-team-drills.md`](purple-team-drills.md) and confirm the alerts still fire.
