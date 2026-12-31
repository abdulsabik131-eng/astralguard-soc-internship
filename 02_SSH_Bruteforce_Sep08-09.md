# Incident Report: SSH Brute Force (Two Cases)

**Analyst:** Abdul Sabik A (SOC Intern) · **Host:** `SERVER-03` · **Severity:** Low · **Status:** Closed, contained

> Server name is anonymised. Attacker IPs are defanged.

## Detection
CrowdSec `crowdsecurity/ssh-bf`, checked against `auth.log` and LimaCharlie network telemetry.

## Cases
| | Case 1 | Case 2 |
|---|---|---|
| Date | 8 Sep 2026 | 9 Sep 2026 |
| Time (UTC) | 14:37:17 – 14:40:14 | 02:19:01 – 02:21:15 |
| Source IP | `176.193.12[.]232` | `213.200.145[.]250` |
| Network | Russia, AS12714 | Sweden, AS1257 / AS39651 |
| Usernames | root, admin, oracle, usuario | root, admin, oracle, usuario, test |

## Findings
- Fast, automated username cycling: consistent with tooling.
- Every attempt failed or timed out. No successful login was found.
- Telemetry showed only inbound connections to the legitimate `sshd` process.
- Similar username lists suggest a common tool (not confirmed).

## Response
Each IP was banned for 720 hours (30 days):
```bash
sudo cscli decisions add --ip <SOURCE_IP> --duration 720h --type ban --reason "ssh brute force"
```

## Recommendations
- Confirm SSH password authentication is disabled (key-based only).
- Watch for the same ASNs and username pattern.

**MITRE ATT&CK:** T1110 (Brute Force)
