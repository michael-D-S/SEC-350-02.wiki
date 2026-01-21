# VyOS Configuration

VyOS uses a commit-based system. Always follow this pattern:

```bash
configure    # Enter configuration mode
# ... make your changes ...
commit       # Apply changes
save         # Make persistent
exit         # Leave configuration mode
```

> ⚠️ **Important**: Changes are NOT saved across reboots until you run `save`

---

## Set Hostname

```bash
configure
set system host-name fw1-yourname
commit
save
exit
```

Logout and log back in to see the new hostname.

---

## Remove DHCP (if present)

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
```

---

## Configure Interfaces

### WAN Interface (eth0)

```bash
configure
set interfaces ethernet eth0 address 10.0.17.X/24
set interfaces ethernet eth0 description "SEC350-WAN"
commit
save
exit
```

Replace `1XX` with your student number.

### DMZ Interface (eth1)

```bash
configure
set interfaces ethernet eth1 address 172.16.50.2/29
set interfaces ethernet eth1 description "DMZ"
commit
save
exit
```

### LAN Interface (eth2)

```bash
configure
set interfaces ethernet eth2 address 172.16.xxx.x/24
set interfaces ethernet eth2 description "LAN"
commit
save
exit
```

---

## Configure Default Route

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

---

## Configure DNS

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

---

## Configure NAT

Enable NAT for DMZ to access the internet:

```bash
configure
set nat source rule 10 description "NAT FROM DMZ to WAN"
set nat source rule 10 outbound-interface name eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade
commit
save
exit
```

---

## Configure DNS Forwarding

Allow DMZ hosts to resolve DNS through fw01:

```bash
configure
set service dns forwarding listen-address 172.16.50.2
set service dns forwarding allow-from 172.16.50.0/29
commit
save
exit
```

---

## Verify Configuration

```bash
show interfaces                    # Check all interfaces
show ip route                      # Check routing table
show nat source rules              # Check NAT configuration
show service dns forwarding        # Check DNS forwarding
ping google.com                    # Test connectivity and DNS
```

---

## Common Issues

**Changes don't persist after reboot**
- Solution: Always run `save` after `commit`

**Can't reach internet from DMZ**
- Check NAT is configured: `show nat source rules`
- Check default route: `show ip route`

**DNS not working**
- Check DNS forwarding: `show service dns forwarding`
- Verify listen-address matches interface IP (172.16.50.2)

---

## Quick Reference

| Command | Purpose |
|---------|---------|
| `configure` | Enter configuration mode |
| `commit` | Apply changes |
| `save` | Save to disk |
| `exit` | Leave configuration mode |
| `show interfaces` | View all interfaces |
| `show ip route` | View routing table |
| `show configuration` | View current config |