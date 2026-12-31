# Server Hardening: CrowdSec, UFW and Log Monitoring

**Analyst:** Abdul Sabik A (SOC Intern) · **Host:** `SERVER-02` (Ubuntu) · **Status:** Completed

> IP addresses, enrollment key and server name are removed.

## Objective
Set up attack detection, restrict inbound traffic and verify logging.

## CrowdSec
```bash
sudo apt install crowdsec
sudo systemctl enable --now crowdsec
sudo cscli console enroll <ENROLLMENT_KEY>
```
Service status was checked to confirm the engine was running.

## UFW firewall
| Setting | Value |
|---|---|
| Incoming | Deny by default |
| Outgoing | Allow by default |
| Allowed | SSH (22), HTTP (80), HTTPS (443), Tailscale |
| Logging | Medium |

## Log monitoring
UFW logs (`/var/log/ufw.log`) were forwarded to Graylog and checked on the server and in the dashboard.

## Verification
- CrowdSec running and UFW active
- SSH, HTTP and HTTPS accessible
- Unauthorised inbound connections blocked
- Logs visible in Graylog
