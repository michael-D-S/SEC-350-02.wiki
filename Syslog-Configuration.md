# Syslog Configuration

## Overview

- **log01** = Syslog server (receives logs)
- **web01** = Syslog client (sends logs)

---

## Syslog Server Setup (log01)

### Install and Start Rsyslog

```bash
sudo dnf install rsyslog
sudo systemctl enable rsyslog
sudo systemctl start rsyslog
sudo systemctl status rsyslog
```

### Configure Firewall

```bash
sudo firewall-cmd --permanent --add-port=514/udp
sudo firewall-cmd --permanent --add-port=514/tcp
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```

You should see `514/tcp` and `514/udp` in the ports list.

### Configure Rsyslog

Edit the rsyslog configuration:
```bash
sudo vi /etc/rsyslog.conf
```

**Uncomment these lines:**

```
module(load="imudp")
input(type="imudp" port="514")

module(load="imtcp")
input(type="imtcp" port="514")
```

Save and exit (`:wq`)

### Restart Rsyslog

```bash
sudo systemctl restart rsyslog
```

### Verify Port is Listening

```bash
sudo ss -tuln | grep 514
```

You should see:
```
udp    0.0.0.0:514
tcp    0.0.0.0:514
```

---

## Syslog Client Setup (web01)

### Install and Start Rsyslog

```bash
sudo dnf install rsyslog
sudo systemctl enable rsyslog
sudo systemctl start rsyslog
sudo systemctl status rsyslog
```

### Configure Client

Create forwarding configuration:
```bash
sudo vi /etc/rsyslog.d/sec350.conf
```

Add this line:
```
user.notice @172.16.50.5
```

Save and exit (`:wq`)

### Restart Rsyslog

```bash
sudo systemctl restart rsyslog
```

---

## Test Syslog

### On log01

Monitor logs in real-time:
```bash
sudo tail -f /var/log/messages
```

Leave this terminal open.

### On web01

Send a test message:
```bash
logger -t test "TESTFROMWEB01TOLOG01"
```

### Verify on log01

You should see a line like:
```
Jan 10 12:30:13 web01-yourname test[1036]: TESTFROMWEB01TOLOG01
```

If you see this, your syslog configuration is working! ✅

---

## Configuration Summary

**Syslog uses:**
- **Port**: 514
- **Protocol**: UDP (single @) or TCP (double @@)
- **Format**: `facility.priority @server-ip`

**Common facilities:**
- `user` - User-level messages
- `auth` - Authentication messages
- `cron` - Cron jobs
- `kern` - Kernel messages

**Common priorities:**
- `emerg` - Emergency (0)
- `alert` - Alert (1)
- `crit` - Critical (2)
- `err` - Error (3)
- `warning` - Warning (4)
- `notice` - Notice (5)
- `info` - Info (6)
- `debug` - Debug (7)

---

## Troubleshooting

**Messages not arriving**
- Check firewall on log01: `sudo firewall-cmd --list-all | grep 514`
- Check rsyslog is running: `sudo systemctl status rsyslog`
- Check network connectivity: `ping 172.16.50.5`
- Check port is listening: `sudo ss -tuln | grep 514`

**Port not listening**
- Verify you uncommented the lines in `/etc/rsyslog.conf`
- Restart rsyslog: `sudo systemctl restart rsyslog`
- Check for errors: `sudo journalctl -u rsyslog -n 50`

**Hostname showing as localhost**
- Set hostname properly: `sudo hostnamectl set-hostname web01-yourname`
- Restart rsyslog: `sudo systemctl restart rsyslog`

---

## Quick Reference

| Command | Purpose |
|---------|---------|
| `sudo systemctl status rsyslog` | Check rsyslog status |
| `sudo systemctl restart rsyslog` | Restart rsyslog |
| `sudo tail -f /var/log/messages` | Monitor logs in real-time |
| `logger -t test "message"` | Send test syslog message |
| `sudo ss -tuln | grep 514` | Check if port 514 is listening |