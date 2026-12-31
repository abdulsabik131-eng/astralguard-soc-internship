# Weekly Alert Report: 28 September – 5 October 2026
**Analyst:** Abdul Sabik A (SOC Intern)

> Server names are anonymised. Attacker IPs are defanged.

## Scope
Three Linux servers. **517 CrowdSec alert records.**

| Server | Records | With ban decision |
|---|---|---|
| SERVER-01 | 424 | 228 |
| SERVER-02 | 83 | 83 |
| SERVER-03 | 10 | 10 |

## Alert categories
| Category | Count |
|---|---|
| SSH brute force / user enumeration | 336 |
| HTTP / CVE probing | 61 |
| Bad user-agent | 42 |
| Technology probing | 27 |
| Sensitive-file probing | 23 |
| HTTP probing / crawling | 20 |
| Admin-interface probing | 6 |
| Manual ban and other | 2 |

## Top sources
- `193.46.255[.]86`: 48 alerts
- `62.60.130[.]242`: 27 alerts
- `62.60.130[.]253`: 23 alerts

## Assessment
The alert data shows automated scanning and brute force. It shows no evidence of compromise, but alert data alone cannot rule it out.

## Log correlation (Graylog)
- SSH alerts checked against `auth.log`.
- Web attack alerts checked against Apache `access.log`.

Detailed results were not recorded in the original weekly report.
