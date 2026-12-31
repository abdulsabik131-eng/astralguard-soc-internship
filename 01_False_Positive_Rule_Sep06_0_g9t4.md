# Detection Tuning: False Positive on SSH Keypair Rule

**Analyst:** Abdul Sabik A (SOC Intern) · **Date:** 6 September 2026 · **Host:** `SERVER-03` · **Severity:** Informational · **Status:** Closed, false positive

## Alert
LimaCharlie EDR: `[T1098.004] SSH Keypair Generated`, forwarded to Slack.

## Investigation
The command line showed a package upgrade script (`dpkg-maintscript-helper`) removing an old config file at `/etc/apparmor.d/ssh-keygen`. The process was `/usr/bin/dash`, **not** the `ssh-keygen` binary.

## Root cause
The rule matched any path or command line that **contained** the text `ssh-keygen`.

## Fix
Before:
```yaml
event: NEW_PROCESS
op: or
rules:
  - op: contains
    path: event/FILE_PATH
    value: ssh-keygen
  - op: contains
    path: event/COMMAND_LINE
    value: ssh-keygen
```
After:
```yaml
event: NEW_PROCESS
op: and
rules:
  - op: is
    path: event/FILE_PATH
    value: /usr/bin/ssh-keygen
  - op: is
    path: event/USER_ID
    value: '0'
```

## Lessons
- Broad substring rules create noise.
- Trade-off: the new rule only covers root, so key generation by other users is not detected.
