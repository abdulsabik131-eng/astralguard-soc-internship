# Alert Report: 14–15 September 2026
**Analyst:** Abdul Sabik A (SOC Intern)

> Server names are anonymised. Attacker IPs are defanged.

## Scope
CrowdSec alerts, mainly on `SERVER-01`. About 93 alerts (46 + 47).

## Notable investigations
### 1. Shellshock attempt (CVE-2014-6271)
- Source: `41.210.154[.]255`, 15 Sep
- Malicious User-Agent tried to read `/etc/passwd`
- Result: **HTTP 403**, rejected

### 2. Multi-technique LFI / SSRF probe
- Source: `34.75.91[.]214`, 14 Sep, about 6 minutes
- Five spoofed crawler user-agents; targeted `/etc/passwd`, process environment and `.env` files
- Result: **404 / 301**, no file content returned

## Other activity
- Repeated SSH brute force from `138.226.239[.]233` / `.234`
- Apache and Exchange CVE probing, `.env` and `.git` scanning

## Recommendations
- Verify Bash is patched.
- Confirm no Vite dev server or open URL-fetch endpoint is exposed.
