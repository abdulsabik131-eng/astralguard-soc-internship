# Weekly Alert Report: 21–28 September 2026
**Analyst:** Abdul Sabik A (SOC Intern)

> Server names are anonymised. Attacker IPs are defanged.

## Scope
`SERVER-01` and `SERVER-02`. About 376 alerts.

## Alert categories (approximate)
| Category | Count |
|---|---|
| SSH brute force | 215 |
| HTTP CVE probing | 35 |
| Sensitive files / admin probing | 31 |
| Bad user-agent | 22 |
| WordPress scanning | 18 |
| Technology probing | 12 |

## Notable investigations
- **Persistent SSH slow brute force:** `89.126.211[.]166` on `SERVER-02`, 30+ ban decisions.
- **Apache CVE-2021-41773 / 42013:** 13+ source IPs; requests returned 400 or were banned.
- **Multi-CVE scanner:** `144.91.78[.]83`, four CVEs in under 60 seconds; 400/404.
- **Exchange CVE-2022-41082 probing:** four source IPs; all 404.

## Recommendations
- Confirm Apache is patched.
- Consider longer bans or range blocks for repeat offenders, after approval.
- Review WordPress plugins and upload directory permissions.
