## Table of Contents
- [VyOS Password Management](#vyos-password-management)
- [SSH Key-Based Authentication](#ssh-key-based-authentication)
- [Logging Authentication Events (authpriv)](#logging-authentication-events-authpriv)
- [Rsyslog Server Configuration](#rsyslog-server-configuration)
- [VyOS Authentication Logging](#vyos-authentication-logging)
- [Common Issues](#common-issues)

---

## VyOS Password Management

### Change Password (Interactive)
```bash
configure
set system login user vyos authentication plaintext-password
# Enter new password when prompted
commit
save
exit
```

### Change Password (Direct)
```bash
configure
set system login user vyos authentication plaintext-password NewPassword123
commit
save
exit
```

### Create New Admin User
```bash
configure
set system login user michael authentication plaintext-password
set system login user michael level admin
commit
save
exit
```

**User Levels:**
- `admin` - Full administrative access
- `operator` - Read-only access

---

## SSH Key-Based Authentication

### Generate SSH Key on mgmt01

**Modern/Recommended (Ed25519):**
```bash
ssh-keygen -t ed25519 -C "michael@mgmt01"
```

**Compatible (RSA 4096-bit):**
```bash
ssh-keygen -t rsa -b 4096 -C "michael@mgmt01"
```

- Press Enter to accept default location: `/home/michael/.ssh/id_ed25519`
- Optionally set a passphrase for additional security

### Copy Public Key to Target Systems
```bash
# Copy to log01
ssh-copy-id michael@172.16.50.5

# Copy to web01
ssh-copy-id michael@172.16.50.3
```

> ⚠️ **Note**: You'll be prompted for password one last time

### Test Passwordless Login
```bash
ssh michael@172.16.50.5    # Should NOT prompt for password
ssh michael@172.16.50.3    # Should NOT prompt for password
```

### Manual Method (if ssh-copy-id unavailable)

**On mgmt01:**
```bash
cat ~/.ssh/id_ed25519.pub
# Copy the entire output
```

**On target system (log01/web01):**
```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
nano ~/.ssh/authorized_keys
# Paste the public key, save and exit
chmod 600 ~/.ssh/authorized_keys
```

### Disable Password Authentication (Optional)

After confirming key-based auth works:

**On target system:**
```bash
sudo nano /etc/ssh/sshd_config
```

Change these lines:
```
PasswordAuthentication no
PubkeyAuthentication yes
```

Restart SSH:
```bash
sudo systemctl restart sshd
```

---

## Logging Authentication Events (authpriv)

### On Client System (web01)

**Step 1: Create rsyslog client config**
```bash
sudo nano /etc/rsyslog.d/sec350.conf
```

**Step 2: Add forwarding rule**
```
# Forward authentication events to log server
authpriv.* @172.16.50.5
```

> ℹ️ **Syntax**: `@` = UDP, `@@` = TCP

**Step 3: Restart rsyslog**
```bash
sudo systemctl restart rsyslog
sudo systemctl status rsyslog
```

**Step 4: Test**
```bash
# Generate test authentication event
logger -p authpriv.notice "Test auth event from web01"

# Or try SSH with wrong password
ssh fakeuser@172.16.50.3
```

### Common authpriv Events

| Event Type | Description |
|------------|-------------|
| SSH logins | Successful and failed login attempts |
| sudo usage | Commands run with elevated privileges |
| su command | User switching attempts |
| User changes | Account creation, modification, deletion |
| Password changes | Password update events |

---

## Rsyslog Server Configuration

### On Log Server (log01)

#### Step 1: Install rsyslog (if needed)
```bash
# Check if installed
systemctl status rsyslog

# Install if missing
sudo dnf install rsyslog
sudo systemctl enable rsyslog
sudo systemctl start rsyslog
```

#### Step 2: Download Dynamic Configuration
```bash
cd /etc/rsyslog.d

# Using wget
sudo wget https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf

# OR using curl
sudo curl -o 03-sec350.conf https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf
```

> 💡 **Tip**: Use `dnf install wget` if wget is not installed

#### Step 3: Edit Main rsyslog.conf
```bash
sudo nano /etc/rsyslog.conf
```

**Uncomment these lines:**
```
# Provides UDP syslog reception
module(load="imudp")
input(type="imudp" port="514")

# Provides TCP syslog reception
module(load="imtcp")
input(type="imtcp" port="514")
```

**Older format (if you see this instead):**
```
$ModLoad imudp
$UDPServerRun 514
```

#### Step 4: Configure Firewall
```bash
# Open syslog ports
sudo firewall-cmd --permanent --add-port=514/udp
sudo firewall-cmd --permanent --add-port=514/tcp
sudo firewall-cmd --reload

# Verify
sudo firewall-cmd --list-all
```

#### Step 5: Restart rsyslog
```bash
sudo systemctl restart rsyslog
sudo systemctl status rsyslog
```

#### Step 6: Verify Listening
```bash
sudo ss -ulnp | grep 514
```

Expected output:
```
UNCONN 0  0  0.0.0.0:514  0.0.0.0:*  users:(("rsyslogd",pid=5568,fd=4))
```

### Dynamic Log Organization

The `03-sec350.conf` creates this structure:
```
/var/log/remote-syslog/
├── Web01-michael/
│   ├── 2026.01.27.sshd.log
│   ├── 2026.01.27.systemd.log
│   └── 2026.01.27.test.log
├── fw01-michael/
│   └── 2026.01.27.login.log
└── rw01-michael/
    └── 2026.01.27.logger.log
```

**Template format:** `/var/log/remote-syslog/%HOSTNAME%/%YEAR%.%MONTH%.%DAY%.%PROGRAM%.log`

### Test Log Reception

**From web01:**
```bash
logger -t test "Test message from web01"
```

**On log01:**
```bash
ls -lR /var/log/remote-syslog/
cat /var/log/remote-syslog/Web01-michael/2026.01.27.test.log
```

---

## VyOS Authentication Logging

### Configure fw01 to Send Auth Logs
```bash
configure
set system syslog remote 172.16.50.5 facility authpriv level info
commit
save
exit
```

**Configuration breakdown:**
- `remote 172.16.50.5` - Log server IP
- `facility authpriv` - Authentication events
- `level info` - Info level and above

### Syslog Severity Levels

| Level | Name | Description |
|-------|------|-------------|
| 0 | emerg | System unusable |
| 1 | alert | Action required immediately |
| 2 | crit | Critical conditions |
| 3 | err | Error conditions |
| 4 | warning | Warning conditions |
| 5 | notice | Normal but significant |
| 6 | info | Informational messages |
| 7 | debug | Debug-level messages |

### Test VyOS Logging
```bash
# Exit VyOS completely
exit
exit

# Try to login with wrong password
ssh vyos@10.0.17.125
# Enter wrong password 2-3 times
```

**Check logs on log01:**
```bash
cd /var/log/remote-syslog/fw01-michael/
ls
cat 2026.01.27.login.log | grep -i fail
```

---

## Common Issues

### Logs Not Appearing on log01

**Check rsyslog status:**
```bash
sudo systemctl status rsyslog
```

**Check if listening:**
```bash
sudo ss -ulnp | grep 514
```

**Check firewall:**
```bash
sudo firewall-cmd --list-all | grep 514
```

**Check for errors:**
```bash
sudo journalctl -u rsyslog -n 50
```

**Check SELinux (if enabled):**
```bash
sudo ausearch -m avc -ts recent | grep rsyslog
```

### Directory Not Created

> ℹ️ **Note**: Directories are created **dynamically** when first log arrives

**Solution:**
1. Send a test log from client
2. Wait a few seconds
3. Check again: `ls /var/log/remote-syslog/`

### wget Command Not Found
```bash
# Install wget
sudo dnf install wget

# OR use curl instead
sudo curl -o filename.conf https://url
```

### Chrome Remote Desktop Display Error

**Issue:** Command starts with `DISPLAY=`

**Solution:** Remove `DISPLAY=` from the beginning:
```bash
# Wrong:
DISPLAY= /opt/google/chrome-remote-desktop/start-host --code="..."

# Correct:
/opt/google/chrome-remote-desktop/start-host --code="..."
```

### Can't SSH from mgmt01 to DMZ

**Check network connectivity:**
```bash
# From mgmt01
ping 172.16.150.2    # Gateway
ping 172.16.50.5     # log01
```

**Check routing on fw01:**
```bash
show ip route
```

**Check if firewall blocking:**
```bash
# On DMZ hosts (web01/log01)
sudo firewall-cmd --list-all | grep ssh
```

---

## Configuration Summary

### Network Details

| System | Network | IP Address | Gateway | DNS |
|--------|---------|------------|---------|-----|
| mgmt01 | LAN | 172.16.150.10/24 | 172.16.150.2 | 172.16.150.2 |
| web01 | DMZ | 172.16.50.3/29 | 172.16.50.2 | 172.16.50.2 |
| log01 | DMZ | 172.16.50.5/29 | 172.16.50.2 | 172.16.50.2 |
| fw01-eth0 | WAN | 10.0.17.125/24 | 10.0.17.2 | 10.0.17.2 |
| fw01-eth1 | LAN | 172.16.150.2/24 | - | - |
| fw01-eth2 | DMZ | 172.16.50.2/29 | - | - |

### FW01 Quick Config Reference

**NAT Rules:**
```bash
# DMZ NAT
set nat source rule 10 description "NAT FROM DMZ to WAN"
set nat source rule 10 outbound-interface name eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade

# LAN NAT
set nat source rule 20 description "NAT for LAN"
set nat source rule 20 outbound-interface name eth0
set nat source rule 20 source address 172.16.150.0/24
set nat source rule 20 translation address masquerade
```

**DNS Forwarding:**
```bash
# DMZ
set service dns forwarding listen-address 172.16.50.2
set service dns forwarding allow-from 172.16.50.0/29

# LAN
set service dns forwarding listen-address 172.16.150.2
set service dns forwarding allow-from 172.16.150.0/24
```

**Syslog:**
```bash
set system syslog remote 172.16.50.5 facility authpriv level info
```

### Verification Commands

| Task | Command |
|------|---------|
| Check interfaces | `show interfaces` |
| Check NAT | `show nat source rules` |
| Check DNS | `show service dns forwarding` |
| Check routes | `show ip route` |
| View logs | `show log` |
| Check syslog config | `show system syslog` |
| Test connectivity | `ping 8.8.8.8` |
| Test DNS | `ping google.com` |

---