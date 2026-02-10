# VyOS Configuration Guide

## Table of Contents
- [Basic Configuration](#basic-configuration)
- [Network Configuration](#network-configuration)
- [Dynamic Routing](#dynamic-routing)
- [Firewall Zones](#firewall-zones)
- [Firewall Rules](#firewall-rules)
- [Debugging Firewall Blocks](#debugging-firewall-blocks)
- [Common Issues](#common-issues)
- [Quick Reference](#quick-reference)

---

## Basic Configuration

### VyOS Configuration Workflow

VyOS uses a commit-based system. Always follow this pattern:
```bash
configure    # Enter configuration mode
# ... make your changes ...
commit       # Apply changes
save         # Make persistent
exit         # Leave configuration mode
```

> ⚠️ **Important**: Changes are NOT saved across reboots until you run `save`

### Set Hostname
```bash
configure
set system host-name fw01-yourname
commit
save
exit
```

Logout and log back in to see the new hostname.

### Remove DHCP (if present)

Check if DHCP is configured:
```bash
show interfaces
```

If DHCP is present, remove it:
```bash
configure
delete interfaces ethernet eth0 address dhcp
delete interfaces ethernet eth1 address dhcp
delete interfaces ethernet eth2 address dhcp
commit
save
```

---

## Network Configuration

### fw01 Interface Layout

| Interface | Zone | Network | Description |
|-----------|------|---------|-------------|
| eth0 | WAN | 10.0.17.0/24 | Internet connection |
| eth1 | LAN | 172.16.150.0/24 | Internal workstations |
| eth2 | DMZ | 172.16.50.0/29 | Public-facing servers |

### Configure Interfaces

**WAN Interface (eth0)**
```bash
configure
set interfaces ethernet eth0 address 10.0.17.X/24
set interfaces ethernet eth0 description "SEC350-WAN"
commit
save
exit
```

**LAN Interface (eth1)**
```bash
configure
set interfaces ethernet eth1 address 172.16.150.1/24
set interfaces ethernet eth1 description "LAN"
commit
save
exit
```

**DMZ Interface (eth2)**
```bash
configure
set interfaces ethernet eth2 address 172.16.50.2/29
set interfaces ethernet eth2 description "DMZ"
commit
save
exit
```

### Configure Default Route
```bash
configure
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
commit
save
exit
```

Test connectivity:
```bash
ping 8.8.8.8
```

### Configure DNS
```bash
configure
set system name-server 10.0.17.2
commit
save
exit
```

Test DNS:
```bash
ping google.com
```

### Configure NAT

Enable NAT for internal networks to access the internet:
```bash
configure
set nat source rule 100 description "NAT from internal to WAN"
set nat source rule 100 outbound-interface name eth0
set nat source rule 100 source address 172.16.0.0/16
set nat source rule 100 translation address masquerade
commit
save
exit
```

### Configure DNS Forwarding

Allow internal hosts to resolve DNS through fw01:
```bash
configure
set service dns forwarding listen-address 172.16.50.2
set service dns forwarding listen-address 172.16.150.1
set service dns forwarding allow-from 172.16.50.0/29
set service dns forwarding allow-from 172.16.150.0/24
commit
save
exit
```

---

## Dynamic Routing

### Configure RIP

RIP (Routing Information Protocol) allows automatic route propagation between routers.
```bash
configure
set protocols rip interface eth0
set protocols rip interface eth1
set protocols rip interface eth2
set protocols rip network 172.16.0.0/16
commit
save
exit
```

### Verify RIP
```bash
show ip route               # See RIP-learned routes (marked with 'R')
show protocols rip          # View RIP configuration
show protocols rip status   # Check RIP status
```

**RIP Details:**
- Protocol: RIPv2 (classless routing support)
- Metric: Hop count
- Convergence Time: 2-3 minutes
- Update Interval: 30 seconds

---

## Firewall Zones

Zone-based firewalls group interfaces into security zones and control traffic between zones.

### Create Zones
```bash
configure
set firewall zone WAN
set firewall zone LAN
set firewall zone DMZ
set firewall zone WAN member interface eth0
set firewall zone LAN member interface eth1
set firewall zone DMZ member interface eth2
commit
save
```

### Verify Zones
```bash
show firewall zone
```

---

## Firewall Rules

### Rule Numbering Convention

- **Rule 1:** Reserved for established/related connections OR allow-all
- **Rules 10, 20, 30+:** Specific service rules

### Create Firewall (Example: WAN-to-DMZ)
```bash
configure

# Create firewall with default deny
set firewall ipv4 name WAN-to-DMZ default-action drop
set firewall ipv4 name WAN-to-DMZ default-log

# Rule 10: Allow HTTP to web server
set firewall ipv4 name WAN-to-DMZ rule 10 action accept
set firewall ipv4 name WAN-to-DMZ rule 10 protocol tcp
set firewall ipv4 name WAN-to-DMZ rule 10 destination address 172.16.50.3
set firewall ipv4 name WAN-to-DMZ rule 10 destination port 80

# Assign firewall to zone
set firewall zone DMZ from WAN firewall name WAN-to-DMZ

commit
save
```

### Allow Return Traffic (Example: DMZ-to-WAN)
```bash
configure

# Create firewall
set firewall ipv4 name DMZ-to-WAN default-action drop
set firewall ipv4 name DMZ-to-WAN default-log

# Rule 1: Allow established/related (return traffic)
set firewall ipv4 name DMZ-to-WAN rule 1 action accept
set firewall ipv4 name DMZ-to-WAN rule 1 protocol all
set firewall ipv4 name DMZ-to-WAN rule 1 state established
set firewall ipv4 name DMZ-to-WAN rule 1 state related

# Assign to zone
set firewall zone WAN from DMZ firewall name DMZ-to-WAN

commit
save
```

### Common Firewall Patterns

**Allow specific service:**
```bash
set firewall ipv4 name [NAME] rule 10 action accept
set firewall ipv4 name [NAME] rule 10 protocol tcp
set firewall ipv4 name [NAME] rule 10 destination address [IP]
set firewall ipv4 name [NAME] rule 10 destination port [PORT]
```

**Allow from specific source:**
```bash
set firewall ipv4 name [NAME] rule 20 action accept
set firewall ipv4 name [NAME] rule 20 protocol tcp
set firewall ipv4 name [NAME] rule 20 source address [SOURCE-IP]
set firewall ipv4 name [NAME] rule 20 destination port [PORT]
```

**Allow established/related (return traffic):**
```bash
set firewall ipv4 name [NAME] rule 1 action accept
set firewall ipv4 name [NAME] rule 1 protocol all
set firewall ipv4 name [NAME] rule 1 state established
set firewall ipv4 name [NAME] rule 1 state related
```

### Verify Firewalls
```bash
show firewall ipv4 name [NAME]      # View specific firewall
show firewall zone                   # View zone assignments
show firewall statistics             # View traffic statistics
```

---

## Debugging Firewall Blocks

### Troubleshooting Process

1. **Reproduce the issue** - Attempt the failing connection
2. **Check logs** - Identify what's being blocked
3. **Analyze the drop** - Determine source, destination, port, protocol
4. **Create rule** - Allow the specific traffic needed
5. **Test** - Verify connection works

### Check Firewall Logs

**Real-time monitoring:**
```bash
tail -f /var/log/messages.1 | grep [FIREWALL-NAME]
```

**Search historical logs:**
```bash
cat /var/log/messages.1 | grep [PORT] | head -1
grep "DPT=1514" /var/log/messages.1
```

### Analyze Log Entry

Example log:
```
[ipv4-NAM-DMZ-to-LAN-default-D] IN=eth2 OUT=eth1 SRC=172.16.50.3 DST=172.16.200.10 PROTO=TCP DPT=1514
```

**Key information:**
- **Firewall:** DMZ-to-LAN
- **Source:** 172.16.50.3
- **Destination:** 172.16.200.10
- **Port:** 1514 (DPT)
- **Protocol:** TCP

### Log Field Reference

| Field | Meaning |
|-------|---------|
| `[ipv4-NAM-NAME-default-D]` | Firewall name that blocked |
| `SRC=x.x.x.x` | Source IP address |
| `DST=x.x.x.x` | Destination IP address |
| `PROTO=TCP/UDP/ICMP` | Protocol |
| `DPT=X` | Destination port |
| `SPT=X` | Source port |

---

## Common Issues

| Problem | Solution |
|---------|----------|
| Changes don't persist after reboot | Always run `save` after `commit` |
| Connection times out | Check BOTH inbound AND outbound firewalls |
| "Connection refused" | Service not running on destination (firewall is allowing it) |
| Works one way only | Missing established/related rule on return path |
| Wrong source IP in rule | Verify actual IP with `ip addr show` |
| Can't reach internet from DMZ/LAN | Check NAT, default route, and firewall rules |
| DNS not working | Verify DNS forwarding listen-address matches interface IPs |
| RIP routes not appearing | Wait 2-3 minutes for convergence; check `show protocols rip` |

---

## Quick Reference

### Basic Commands

| Command | Purpose |
|---------|---------|
| `configure` | Enter configuration mode |
| `commit` | Apply changes |
| `save` | Save to disk (persist across reboots) |
| `exit` | Leave configuration mode |

### Show Commands

| Command | Purpose |
|---------|---------|
| `show interfaces` | View all interfaces |
| `show ip route` | View routing table |
| `show configuration` | View current config |
| `show configuration commands` | Export config as commands |
| `show firewall zone` | View firewall zones |
| `show firewall ipv4 name [NAME]` | View specific firewall rules |
| `show protocols rip` | View RIP configuration |
| `show nat source rules` | View NAT rules |

### Verification Commands
```bash
show interfaces                    # Check all interfaces
show ip route                      # Check routing table
show nat source rules              # Check NAT configuration
show service dns forwarding        # Check DNS forwarding
show protocols rip                 # Check RIP configuration
show firewall zone                 # Check firewall zones
show firewall ipv4 name [NAME]    # Check specific firewall
ping google.com                    # Test connectivity and DNS
```

### Export Configuration
```bash
# View configuration as commands (for backup/documentation)
show configuration commands

# Save to file
show configuration commands > /config/fw01-backup.txt
```

---

## Tips and Best Practices

✅ **Always `commit` and `save`** - Changes aren't persistent without both  
✅ **Use `default-log`** - Essential for troubleshooting firewall blocks  
✅ **Rule 1 for established/related** - Allows return traffic  
✅ **Check logs when debugging** - Don't guess, verify with actual data  
✅ **Test incrementally** - Configure one firewall at a time  
✅ **Backup configs regularly** - Use `show configuration commands`

---

## External Resources

- [VyOS Official Documentation](https://docs.vyos.io/)
- [VyOS Firewall Guide](https://docs.vyos.io/en/latest/configuration/firewall/)
- [VyOS Zone-Based Firewall](https://docs.vyos.io/en/latest/configuration/firewall/zone.html)
- [NIST Firewall Guidelines](https://csrc.nist.gov/publications/detail/sp/800-41/rev-1/final)

---

**Last Updated:** February 2026