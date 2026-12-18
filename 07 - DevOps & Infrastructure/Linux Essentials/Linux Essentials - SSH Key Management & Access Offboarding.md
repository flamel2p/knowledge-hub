---
title: Linux Essentials - SSH Key Management & Access Offboarding
aliases: [SSH keys, ed25519, authorized_keys, SSH certificates, Tailscale SSH, offboarding access, contractor access, revoke SSH key, sshd_config hardening, hardware security keys SSH, access inventory, least privilege servers]
type: deep-dive
domain: devops
tags: [domain/devops, type/deep-dive, topic/linux, topic/ssh, topic/access-management]
status: draft
created: 2026-12-18
updated: 2026-12-18
version_checked: "OpenSSH 9.x/10.x (ed25519, FIDO2 sk keys, certificates) · Ubuntu 24.04 LTS · Tailscale SSH · Coolify 4.x server keys — 2026-12"
parent: "[[Linux Essentials]]"
related: ["[[Linux Essentials - VPS Hardening Runbook]]", "[[Linux Essentials - Networking, Firewalls & Tailscale]]", "[[Coolify - Operations, Backups & Hardening]]", "[[n8n - Managing Multiple Client Instances]]", "[[Cloudflare - Zero Trust Tunnel & Access]]", "[[Authentication & Authorization - Session Management & Account Recovery]]"]
---

# Linux Essentials - SSH Key Management & Access Offboarding

> [!info] Deep dive of [[Linux Essentials]]

> [!abstract] TL;DR
> With many client VPSs, the real risk isn't brute force but **stale access**: old laptops' keys, ex-contractors, shared root keys, forgotten Coolify server keys.
> - **One key per person per device** (ed25519, ideally **FIDO2 hardware-backed** `sk-ssh-ed25519`). Never share keys. **Named comments** (`zp@macbook-2026`).
> - **No password auth, no root login**: personal sudo users. Restrict SSH to **Tailscale** or a firewall allow-list.
> - **Access inventory** per server: who has which key, why, and since when. Reviewed quarterly.
> - **Offboarding runbook**: remove keys from every server, revoke Tailscale/Cloudflare Access/Coolify/GitHub access, rotate shared secrets they could see, and record it.
> - At scale, **SSH certificates** (short-lived, signed by a CA) or **Tailscale SSH** replace scattered `authorized_keys` files.

## Concept
| Control | Purpose | Implementation |
|---|---|---|
| Personal keys per device | Accountability, easy revocation | ed25519 / sk-ed25519 |
| Passphrase / hardware key | Stolen laptop ≠ server access | ssh-agent with timeout, YubiKey |
| No root, no passwords | Reduce attack surface | `PermitRootLogin no`, `PasswordAuthentication no` |
| Network restriction | Hide SSH from the internet | Tailscale only, or UFW allow-list |
| Access inventory | Know who can log in | Spreadsheet/DB per server |
| Short-lived certificates | Automatic expiry | `ssh-keygen -s ca -V +8h` |
| Audit | Who logged in when | `journalctl -u ssh`, auth logs |

**Access types to track per client**:

| Access | Where to revoke |
|---|---|
| SSH keys | `~/.ssh/authorized_keys` on each server (all users) |
| Tailscale | Admin console (device + user) |
| Coolify | Users/teams, API tokens, server SSH keys |
| Cloudflare | Account members, Access policies, API tokens |
| GitHub | Org/repo members, deploy keys, PATs, Actions secrets |
| Supabase / n8n / registries | Members, API keys, credentials |

## How It Works
```mermaid
flowchart LR
  INV[("Access inventory: person × server × key × purpose")] --> ON["Onboarding: add personal key, Tailscale ACL, least-privilege sudo"]
  INV --> REV["Quarterly review: remove unused keys"]
  INV --> OFF["Offboarding: remove keys everywhere → revoke Tailscale/Coolify/Cloudflare/GitHub → rotate exposed secrets → log"]
  OFF --> AUDIT["Verify: ssh attempt fails, auth logs reviewed"]
```

## Practical Usage
**Generate a hardware-backed key** (YubiKey) or a standard one:
```bash
ssh-keygen -t ed25519-sk -O resident -C "zp@yubikey-2026"     # FIDO2, touch required
ssh-keygen -t ed25519 -a 100 -C "zp@macbook-2026"             # fallback, with a strong passphrase
```
**sshd hardening** (`/etc/ssh/sshd_config.d/99-hardening.conf`):
```text
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
AllowUsers zp deploy
MaxAuthTries 3
LoginGraceTime 20
X11Forwarding no
```
```bash
sudo sshd -t && sudo systemctl reload ssh      # validate before reload; keep a second session open
```
**Restrict SSH to Tailscale**:
```bash
sudo ufw allow in on tailscale0 to any port 22 proto tcp
sudo ufw delete allow 22/tcp                   # remove public SSH (after confirming Tailscale access works)
```
**Audit keys across servers** (from your admin machine, over Tailscale):
```bash
for h in $(cat servers.txt); do
  echo "== $h"; ssh "$h" 'for f in /root/.ssh/authorized_keys /home/*/.ssh/authorized_keys; do [ -f "$f" ] && echo "$f" && awk "{print \$NF}" "$f"; done'
done
```
**Remove a departed contractor's key everywhere**:
```bash
for h in $(cat servers.txt); do
  ssh "$h" "sudo sed -i '/contractor-ali@/d' /home/*/.ssh/authorized_keys /root/.ssh/authorized_keys 2>/dev/null; echo done \$(hostname)"
done
```
**SSH certificates** (short-lived access without editing authorized_keys):
```bash
# one-time on servers: trust the CA
echo "TrustedUserCAKeys /etc/ssh/ca.pub" | sudo tee /etc/ssh/sshd_config.d/10-ca.conf
# issue an 8-hour cert for a contractor's public key, principal 'deploy'
ssh-keygen -s ca_key -I contractor-ali -n deploy -V +8h contractor_ed25519.pub
```
**Wrong way**:
```text
❌ One shared "team" private key copied to everyone       → can't revoke one person without rotating for all
❌ Root login with key, password auth left on            → brute-force surface, no accountability
❌ Contractor keys left on servers after the project      → lingering access to client data for years
❌ Coolify's server private key copied to laptops          → full control of every managed server
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Personal, device-specific keys with comments | Always | Shared keys |
| SSH only via Tailscale/allow-list | All client VPSs | Port 22 open to the world |
| Time-boxed contractor access (certs or calendar reminder) | Contractors | Indefinite access |
| Quarterly access review per client | Retainers | Review only after incidents |
| Offboarding checklist covering all platforms | Staff/contractor exit | Removing only GitHub access |
| Break-glass access documented (provider console) | Lockouts | Disabling all fallback paths |

## Performance & Trade-offs
- **Tailscale SSH** centralizes auth (SSO, ACLs, session recording on some plans) but adds a dependency on Tailscale. Keep provider console access as break-glass ([[Linux Essentials - Networking, Firewalls & Tailscale]]).
- **SSH certificates** remove key sprawl but need a CA process (who signs, where the CA key lives). Worth it once you have several people and many servers.
- **Hardware keys** are the strongest protection against stolen laptops/malware, at the cost of a physical token and a backup key.
- **Automation (Ansible)** to manage `authorized_keys` makes add/remove consistent across fleets, but it's another tool to maintain.

## Tips & Reminders
> [!tip] In ZP's stack
> - **Solo founder with contractors**: give contractors access only to the specific client servers/projects they need, via Tailscale ACL + personal key, with an end date in your access inventory. Remove on the end date even if they "might help later".
> - **Coolify holds the keys to everything**: protect its admin with MFA + Cloudflare Access, and rotate its server SSH key if a person with Coolify admin leaves ([[Coolify - Operations, Backups & Hardening]]).
> - **Client handover**: transfer server/root access to the client's designated admin, remove your own keys if the contract ends, and document it in writing (liability boundary) ([[n8n - Managing Multiple Client Instances]]).

- Keep your own keys on two hardware tokens (primary + backup) stored separately.
- Use `ssh-agent` with timeouts (`ssh-add -t 4h`), and avoid forwarding agents to untrusted hosts.
- Review `last`/`journalctl -u ssh` after offboarding for any late logins.
- Rotate shared secrets the person could have seen (env files, DB passwords, API keys).

## Version Notes
| Version / date | Change relevant here |
|---|---|
| OpenSSH 8.2 (2020) | FIDO/U2F security key support (`-sk` keys) |
| OpenSSH 8.8 | `ssh-rsa` (SHA-1) signatures disabled by default |
| OpenSSH 9.x (2022–25) | Ongoing hardening. Post-quantum hybrid key exchange default (9.9+) |
| OpenSSH 10.0 (2025) | DSA removed. Further defaults tightened (verify) |
| Ubuntu 24.04 LTS | Socket-activated `ssh.socket`, so config changes may need socket restart |

> [!warning] Unverified — check before relying on this
> OpenSSH 10.x default changes and Ubuntu 24.04 `ssh.socket` behaviour details weren't verified this run. Test sshd config changes with a second session open.

## Critical Issues & Gotchas
> [!danger] Locking yourself out
> Disabling password auth, changing `AllowUsers`, or closing port 22 before confirming key/Tailscale access works can lock everyone out of a client server. Always keep an existing session open, validate with `sshd -t`, test a new login before closing, and know the provider's web console break-glass path.

> [!danger] Forgotten access after people leave
> Ex-contractors' keys, unrevoked Tailscale devices, Coolify accounts and API tokens are the most common path to "inside" breaches. Liability for client data loss then falls on you. Maintain an access inventory, run the offboarding checklist the same day, rotate shared secrets, and review quarterly ([[Authentication & Authorization - Session Management & Account Recovery]]).

- **Keys in multiple users' files** (`root`, `ubuntu`, app users): remove from all.
- **Cloud-init** may re-add keys on reboot or rebuild. Check provider metadata and Hostinger panel keys.
- **Deploy keys** (GitHub) on servers grant repo access. Scope them read-only per repo.
- **Agent forwarding** to compromised hosts lets attackers use your keys while connected.

## Related
- [[Linux Essentials]]
- [[Linux Essentials - VPS Hardening Runbook]] — baseline server hardening
- [[Linux Essentials - Networking, Firewalls & Tailscale]] — network-level SSH restriction
- [[Coolify - Operations, Backups & Hardening]] — Coolify keys and admin access
- [[n8n - Managing Multiple Client Instances]] — fleet-wide access hygiene
- [[Cloudflare - Zero Trust Tunnel & Access]] — browser-based admin access

## References
- https://man.openbsd.org/sshd_config
- https://www.openssh.com/releasenotes.html
- https://tailscale.com/kb/1193/tailscale-ssh
- https://developers.yubico.com/SSH/Securing_SSH_with_FIDO2.html
- https://man.openbsd.org/ssh-keygen#CERTIFICATES
