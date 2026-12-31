# EDR Alert Triage: .htaccess Check in WordPress Uploads

**Analyst:** Abdul Sabik A (SOC Intern) · **Date:** 13 September 2026 · **Host:** `SERVER-01` · **Status:** Closed, confirmed legitimate activity

> Server, user and site names are anonymised.

## Alert
LimaCharlie flagged a command checking for `.htaccess` in the WordPress uploads folder:

```bash
sudo find /var/www/html/<site>/wp-content/uploads -maxdepth 1 -name .htaccess
```
Attackers may run this kind of check before uploading a malicious script.

## Investigation
- Process chain: interactive `bash` session → `sudo` → `find`
- User: `user2` (UID 1000), elevating with `sudo`
- No sign in this process chain of a webshell or web-server process

## Escalation and outcome
As a new intern, I did not know whether `user2` was an authorised account, so I escalated it to my senior. The team confirmed it is a legitimate company user.

## Security gap found
The top level of the uploads folder had no `.htaccess` (only the `wc-logs` subfolder had one). Depending on the Apache configuration, an uploaded PHP file could execute there.

**Recommendation:** block PHP execution in `wp-content/uploads` and test it.

## Lesson
Check the authorised user and admin list early. When unsure, escalate with evidence.
