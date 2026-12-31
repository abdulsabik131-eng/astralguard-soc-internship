# IOC Investigation: Internet-Facing Linux Server

**Investigator:** Abdul Sabik A (SOC Intern) · **Date:** September 2026 · **Host:** `SERVER-01` · **Status:** Closed

> Server names, user accounts and people are anonymised. Attacker IPs are defanged.

## 1. Problem
After a training demonstration, there was a concern that security controls on `SERVER-01` had been left disabled.

## 2. Scope and Tools
Server health, SSH authentication, sudo activity, Apache logs, CrowdSec alerts and decisions, CrowdSec firewall bouncer, UFW.

## 3. Investigation

| Check | Command | Result |
|---|---|---|
| Health | `uptime`, `free -h`, `df -h`, `systemctl --failed` | No failed services, disk 23% used |
| Password logins | `sudo grep -i "Accepted password" /var/log/auth.log` | No successful password logins found |
| Sudo activity | `sudo grep "sudo:session" /var/log/auth.log` | Only authorised accounts (`user1`, `user2`) |
| Alerts | `sudo cscli alerts list --since 7d -l 0` | SSH brute force, user enumeration, web and CVE probing |
| Enforcement | `systemctl status crowdsec-firewall-bouncer`, `ufw status verbose` | **Bouncer stopped, UFW inactive** |

## 4. Key Finding
CrowdSec was **detecting** attacks and creating ban decisions, but the bans were **not being enforced**: the firewall bouncer was stopped and not enabled at boot. UFW was also inactive.

## 5. Fix

```bash
# Allow required services first to avoid lockout
sudo ufw default deny incoming
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
sudo ufw logging medium

sudo systemctl enable --now crowdsec-firewall-bouncer
```

**Verification:** bouncer active and enabled; `ss -tulpn` showed only ports 22, 80 and 443 among TCP services listening externally; website and remote access still worked.

## 6. Indicators of Compromise

| Activity | Source IPs (sample) | Outcome |
|---|---|---|
| SSH brute force / user enumeration | `39.108.91[.]46`, `171.243.149[.]238`, `59.22.201[.]143` | No successful login found |
| Web and CVE probing | `144.91.78[.]83`, `154.72.205[.]122`, `62.146.232[.]110` | No successful exploitation found in reviewed logs |

CVEs probed: CVE-2021-41773, CVE-2021-42013 (Apache), CVE-2018-20062 (ThinkPHP), CVE-2017-9841 (PHPUnit).

## 7. Conclusion
No confirmed indicator of compromise in the reviewed evidence. The enforcement gap was closed and verified.

## 8. Recommendations and Lessons
- Monitor and alert if CrowdSec or the bouncer stops.
- Re-check security services after every demo or change.
- Detection is not protection: verify that bans are actually enforced.
- Future check: also review `Accepted publickey` entries, since the server uses key-based SSH.
