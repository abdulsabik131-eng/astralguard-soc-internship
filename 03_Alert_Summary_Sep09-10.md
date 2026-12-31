# Alert Summary: 9–10 September 2026
**Analyst:** Abdul Sabik A (SOC Intern)

> Server names are anonymised. Attacker IPs are defanged.

## Scope
`SERVER-01`, CrowdSec alerts, 9 Sep 22:09 to 10 Sep 12:52. About 28 alerts.

## Findings
| Scenario | Count |
|---|---|
| SSH time-based brute force / user enumeration | 17 |
| Apache CVE-2021-41773 / 42013 attempts | 6 (3 pairs) |
| SSH brute force / slow brute force | 3 |
| Sensitive-file probing | 1 |
| Bad user-agent | 1 |

## Key IOCs
- `138.226.239[.]233` / `.234`: repeated SSH brute force
- `43.128.131[.]29`, `107.170.64[.]105`, `136.0.57[.]52`: Apache exploit attempts

## Assessment
Highest priority: the Apache path traversal / RCE attempts. At the time of this report, their failure was **not yet verified**.

## Recommendations
- Check Apache version, CGI configuration and response codes.
- Consider longer bans for repeat SSH sources.
