## Overview
By default, rsyslog uses traditional timestamp format without timezone or year information. This makes correlating events across systems in different timezones very difficult.

**What we're fixing:**
- ❌ Traditional: `Jan 15 11:54:35 rw01-luna test: timingiseverything`
- ✅ ISO 8601: `2026-01-15T11:58:19.674131-05:00 rw01-michael test: timingiseverything`

---

## Xubuntu / Ubuntu / Debian Systems

### Configuration File Location
- Main config: `/etc/rsyslog.conf`
- Drop-in configs: `/etc/rsyslog.d/*.conf`
- Log file: `/var/log/syslog`

### Enable High-Precision Timestamps

**Step 1: Edit rsyslog configuration**
```bash
sudo nano /etc/rsyslog.conf
```

**Step 2: Comment out traditional format**

Find this line:
```
$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat
```

Change to:
```
#$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat
```

**Step 3: Restart rsyslog**
```bash
sudo systemctl restart rsyslog
```

**Step 4: Test the change**
```bash
logger -t test "Testing new timestamp format"
sudo cat /var/log/syslog | grep test
```

You should see the new ISO 8601 format with timezone.

---

## Rocky Linux / RHEL / CentOS Systems

### Configuration File Location
- Main config: `/etc/rsyslog.conf`
- Drop-in configs: `/etc/rsyslog.d/*.conf`
- Log file: `/var/log/messages` (NOT `/var/log/syslog`)

### Enable High-Precision Timestamps

**Step 1: Edit rsyslog configuration**
```bash
sudo nano /etc/rsyslog.conf
```

**Step 2: Comment out traditional format**

Find one of these lines:
```
$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat
```
OR
```
module(load="builtin:omfile" Template="RSYSLOG_TraditionalFileFormat")
```

Comment it out:
```
#$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat
```

**Step 3: Restart rsyslog**
```bash
sudo systemctl restart rsyslog
```

**Step 4: Test the change**
```bash
logger -t test "Testing timestamp on Rocky"
sudo cat /var/log/messages | grep test
```

---

## ISO 8601 Format Breakdown
```
2026-01-15T11:58:19.674131-05:00
│    │  │  │  │  │  │      └─ Timezone offset (-05:00 = EST)
│    │  │  │  │  │  └──────── Microseconds
│    │  │  │  │  └─────────── Seconds
│    │  │  │  └────────────── Minutes
│    │  │  └───────────────── Hour (24-hour format)
│    │  └──────────────────── Day
│    └─────────────────────── Month
└──────────────────────────── Year
```

**Benefits:**
- Full date including year
- Microsecond precision
- Timezone offset clearly indicated
- International standard (RFC 3339)
- Essential for forensics and multi-system correlation

---

## VyOS Systems

> ℹ️ **Note**: VyOS logs with UTC timezone by default and includes year information. While not as granular as ISO 8601, it's sufficient for most use cases.

---

## Troubleshooting

**Timestamps not changing?**
```bash
# Check for syntax errors
sudo rsyslogd -N1

# Verify service is running
sudo systemctl status rsyslog

# Check for multiple config files
ls -la /etc/rsyslog.d/

# View actual config being used
sudo rsyslogd -d 2>&1 | grep -i template
```

**Still seeing old format?**
- Verify you commented out the correct line
- Some versions have multiple template definitions
- Ensure you restarted rsyslog (not just reloaded)
- Check for conflicting configurations in `/etc/rsyslog.d/`

---

## Quick Reference

| Operating System | Config File | Log Location | Command to Test |
|-----------------|-------------|--------------|-----------------|
| Ubuntu/Xubuntu | `/etc/rsyslog.conf` | `/var/log/syslog` | `sudo cat /var/log/syslog` |
| Rocky/RHEL | `/etc/rsyslog.conf` | `/var/log/messages` | `sudo cat /var/log/messages` |
| VyOS | Built-in | `/var/log/messages` | `show log` |

---

## References
- rsyslog documentation: https://www.rsyslog.com/doc/
- RFC 3339 (ISO 8601): https://tools.ietf.org/html/rfc3339