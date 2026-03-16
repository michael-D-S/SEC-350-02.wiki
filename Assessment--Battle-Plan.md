# SEC-350 Assessment Playbook

---

## Golden Rules

> **WARNING:** Get ALL connectivity working BEFORE creating firewall zones. Debug services and firewalls separately.

> **WARNING:** Do NOT use 10.0.17.2 as your WAN IP — it is the shared gateway and will break other students.

> **WARNING:** Set hostname and named sudo user on every VM first. Do this before anything else.

> **NOTE:** Don't work serially — while something reboots, configure another system.

> **NOTE:** Check every VM's network adapter in Proxmox before starting. Wrong segment = no connectivity.

> **NOTE:** Firewall debug: `tail -f /var/log/messages | grep 'default-D'`

---

## Network Topology

| VM | Zone | IP | Role |
|---|---|---|---|
| edge01 (VyOS) | eth0=WAN / eth1=LAN / eth2=DMZ | 10.0.17.125 / 172.16.150.2 / 172.16.50.2 | Firewall/Router (replaces fw01) |
| nginx01 (Ubuntu) | DMZ | 172.16.50.3/29 | Web server — custom page (replaces web01) |
| jump (Ubuntu) | DMZ | 172.16.50.4/29 | Jump box — SSH key access from traveler |
| dhcp01 (Ubuntu) | LAN | 172.16.150.200/24 | DHCP server — pool .100 to .150 |
| traveler (Windows) | WAN | 10.0.17.X/24 | Road warrior (replaces rw01) |
| wks01 (Windows) | LAN | DHCP (.100-.150) | LAN client |
| mgmt01 (Xubuntu) | LAN | 172.16.150.10/24 | Management workstation |
| wazuh (Ubuntu) | MGMT | 172.16.200.10/28 | SIEM server |

---

## Phase 1 — Configure edge01 (VyOS Firewall)

> **WARNING:** fw01 has eth1=LAN and eth2=DMZ. Verify edge01's Proxmox adapter order matches before pasting commands. Swap eth1/eth2 throughout if needed.

> **NOTE:** Do all routing/NAT/DNS steps first. Only add firewall zones after connectivity is verified end to end.

### Step 1 — Add third interface in Proxmox

In Proxmox open edge01 Hardware tab > Add > Network Device. Set bridge to SEC350-LAN. This creates eth2.

### Step 2 — Set hostname
```
configure
set system host-name edge01-michael
commit
save
exit
```

### Step 3 — Delete DHCP addresses and configure interfaces
```
configure
# Remove DHCP if present:
delete interfaces ethernet eth0 address dhcp
delete interfaces ethernet eth1 address dhcp
commit

# Set descriptions:
set interfaces ethernet eth0 description 'SEC350-WAN'
set interfaces ethernet eth1 description 'LAN'
set interfaces ethernet eth2 description 'DMZ'

# Set IPs (replace WAN IP with yours from assignment sheet):
set interfaces ethernet eth0 address '10.0.17.125/24'
set interfaces ethernet eth1 address '172.16.150.2/24'
set interfaces ethernet eth2 address '172.16.50.2/29'
commit
save
```

### Step 4 — Default route and DNS
```
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server '10.0.17.2'
commit
save
# Verify: ping -c 1 google.com
```

### Step 5 — NAT source rules
```
set nat source rule 10 description 'NAT From DMZ to WAN'
set nat source rule 10 outbound-interface name 'eth0'
set nat source rule 10 source address '172.16.50.0/29'
set nat source rule 10 translation address 'masquerade'

set nat source rule 20 description 'NAT For LAN'
set nat source rule 20 outbound-interface name 'eth0'
set nat source rule 20 source address '172.16.150.0/24'
set nat source rule 20 translation address 'masquerade'

set nat source rule 30 description 'NAT From MGMT to WAN'
set nat source rule 30 outbound-interface name 'eth0'
set nat source rule 30 source address '172.16.200.0/28'
set nat source rule 30 translation address 'masquerade'
commit
save
```

### Step 6 — NAT destination rules (port forwarding)
```
set nat destination rule 10 description 'HTTP->WEB01'
set nat destination rule 10 destination port '80'
set nat destination rule 10 inbound-interface name 'eth0'
set nat destination rule 10 protocol 'tcp'
set nat destination rule 10 translation address '172.16.50.3'
set nat destination rule 10 translation port '80'

set nat destination rule 20 description 'SSH to Jump'
set nat destination rule 20 destination port '22'
set nat destination rule 20 inbound-interface name 'eth0'
set nat destination rule 20 protocol 'tcp'
set nat destination rule 20 translation address '172.16.50.4'
set nat destination rule 20 translation port '22'
commit
save
```

### Step 7 — DNS forwarding
```
set service dns forwarding listen-address '172.16.50.2'
set service dns forwarding allow-from '172.16.50.0/29'
set service dns forwarding listen-address '172.16.150.2'
set service dns forwarding allow-from '172.16.150.0/24'
set service dns forwarding system
commit
save
# Verify from nginx01: ping google.com should now resolve
```

### Step 8 — RIP
```
set protocols rip interface eth1
set protocols rip network '172.16.50.0/29'
commit
save
```

### Step 9 — Restrict SSH to LAN interface only
```
set service ssh listen-address '172.16.150.2'
commit
save
```

### Step 10 — Firewall zones

> **WARNING:** Only do this after all connectivity is verified. Use ping and curl to test first.
```
set firewall zone WAN
set firewall zone DMZ
set firewall zone LAN
set firewall zone WAN member interface 'eth0'
set firewall zone LAN member interface 'eth1'
set firewall zone DMZ member interface 'eth2'
commit
save
```

### Step 11 — Firewall rule sets
```
# DMZ-to-LAN
set firewall ipv4 name DMZ-to-LAN default-action 'drop'
set firewall ipv4 name DMZ-to-LAN default-log
set firewall ipv4 name DMZ-to-LAN rule 1 action 'accept'
set firewall ipv4 name DMZ-to-LAN rule 1 protocol 'all'
set firewall ipv4 name DMZ-to-LAN rule 1 state 'established'
set firewall ipv4 name DMZ-to-LAN rule 1 state 'related'
set firewall ipv4 name DMZ-to-LAN rule 10 action 'accept'
set firewall ipv4 name DMZ-to-LAN rule 10 description 'Wazuh agent communications with Wazuh server'
set firewall ipv4 name DMZ-to-LAN rule 10 destination address '172.16.200.10'
set firewall ipv4 name DMZ-to-LAN rule 10 destination port '1514-1515'
set firewall ipv4 name DMZ-to-LAN rule 10 protocol 'tcp'

# DMZ-to-WAN
set firewall ipv4 name DMZ-to-WAN default-action 'drop'
set firewall ipv4 name DMZ-to-WAN default-log
set firewall ipv4 name DMZ-to-WAN rule 1 action 'accept'
set firewall ipv4 name DMZ-to-WAN rule 1 protocol 'all'
set firewall ipv4 name DMZ-to-WAN rule 1 state 'established'
set firewall ipv4 name DMZ-to-WAN rule 1 state 'related'
set firewall ipv4 name DMZ-to-WAN rule 10 action 'accept'
set firewall ipv4 name DMZ-to-WAN rule 10 source address '172.16.50.4'

# LAN-to-DMZ
set firewall ipv4 name LAN-to-DMZ default-action 'drop'
set firewall ipv4 name LAN-to-DMZ default-log
set firewall ipv4 name LAN-to-DMZ rule 1 action 'accept'
set firewall ipv4 name LAN-to-DMZ rule 1 protocol 'all'
set firewall ipv4 name LAN-to-DMZ rule 1 state 'established'
set firewall ipv4 name LAN-to-DMZ rule 1 state 'related'
set firewall ipv4 name LAN-to-DMZ rule 10 action 'accept'
set firewall ipv4 name LAN-to-DMZ rule 10 destination address '172.16.50.3'
set firewall ipv4 name LAN-to-DMZ rule 10 destination port '80'
set firewall ipv4 name LAN-to-DMZ rule 10 protocol 'tcp'
set firewall ipv4 name LAN-to-DMZ rule 20 action 'accept'
set firewall ipv4 name LAN-to-DMZ rule 20 destination port '22'
set firewall ipv4 name LAN-to-DMZ rule 20 protocol 'tcp'
set firewall ipv4 name LAN-to-DMZ rule 20 source address '172.16.150.10'
set firewall ipv4 name LAN-to-DMZ rule 30 action 'accept'
set firewall ipv4 name LAN-to-DMZ rule 30 destination address '172.16.50.4'
set firewall ipv4 name LAN-to-DMZ rule 30 destination port '80'
set firewall ipv4 name LAN-to-DMZ rule 30 protocol 'tcp'
set firewall ipv4 name LAN-to-DMZ rule 40 action 'accept'
set firewall ipv4 name LAN-to-DMZ rule 40 destination address '172.16.50.4'
set firewall ipv4 name LAN-to-DMZ rule 40 destination port '22'
set firewall ipv4 name LAN-to-DMZ rule 40 protocol 'tcp'
set firewall ipv4 name LAN-to-DMZ rule 40 source address '172.16.150.50'

# LAN-to-WAN
set firewall ipv4 name LAN-to-WAN default-action 'drop'
set firewall ipv4 name LAN-to-WAN default-log
set firewall ipv4 name LAN-to-WAN rule 1 action 'accept'
set firewall ipv4 name LAN-to-WAN rule 1 protocol 'all'
set firewall ipv4 name LAN-to-WAN rule 1 source address '172.16.150.0/24'

# WAN-to-DMZ
set firewall ipv4 name WAN-to-DMZ default-action 'drop'
set firewall ipv4 name WAN-to-DMZ default-log
set firewall ipv4 name WAN-to-DMZ rule 1 action 'accept'
set firewall ipv4 name WAN-to-DMZ rule 1 state 'established'
set firewall ipv4 name WAN-to-DMZ rule 1 state 'related'
set firewall ipv4 name WAN-to-DMZ rule 10 action 'accept'
set firewall ipv4 name WAN-to-DMZ rule 10 destination address '172.16.50.3'
set firewall ipv4 name WAN-to-DMZ rule 10 destination port '80'
set firewall ipv4 name WAN-to-DMZ rule 10 protocol 'tcp'
set firewall ipv4 name WAN-to-DMZ rule 20 action 'accept'
set firewall ipv4 name WAN-to-DMZ rule 20 destination address '172.16.50.4'
set firewall ipv4 name WAN-to-DMZ rule 20 destination port '22'
set firewall ipv4 name WAN-to-DMZ rule 20 protocol 'tcp'

# WAN-to-LAN
set firewall ipv4 name WAN-to-LAN default-action 'drop'
set firewall ipv4 name WAN-to-LAN default-log
set firewall ipv4 name WAN-to-LAN rule 1 action 'accept'
set firewall ipv4 name WAN-to-LAN rule 1 protocol 'all'
set firewall ipv4 name WAN-to-LAN rule 1 state 'established'
set firewall ipv4 name WAN-to-LAN rule 1 state 'related'
commit
save
```

### Step 12 — Assign rule sets to zones
```
set firewall zone DMZ from LAN firewall name 'LAN-to-DMZ'
set firewall zone DMZ from WAN firewall name 'WAN-to-DMZ'
set firewall zone LAN from DMZ firewall name 'DMZ-to-LAN'
set firewall zone LAN from WAN firewall name 'WAN-to-LAN'
set firewall zone WAN from DMZ firewall name 'DMZ-to-WAN'
set firewall zone WAN from LAN firewall name 'LAN-to-WAN'
commit
save
```

---

## Phase 2 — Configure nginx01 (Ubuntu DMZ Web Server)

> **NOTE:** nginx01 is Ubuntu — use apt and netplan, not dnf and nmtui.

### Step 1 — Proxmox

Verify nginx01's network adapter is on the SEC350-DMZ bridge.

### Step 2 — Set static IP via netplan
```bash
sudo nano /etc/netplan/50-cloud-init.yaml
```

Content:
```yaml
network:
  version: 2
  ethernets:
    ens18:
      addresses: [172.16.50.3/29]
      routes:
        - to: default
          via: 172.16.50.2
      nameservers:
        addresses: [172.16.50.2]
```
```bash
sudo netplan apply
ping -c 1 google.com
```

### Step 3 — Hostname and sudo user
```bash
sudo hostnamectl set-hostname nginx01-michael
sudo adduser michael
sudo usermod -aG sudo michael
```

### Step 4 — Disable host firewall
```bash
sudo ufw disable
sudo systemctl disable ufw
sudo ufw status
```

### Step 5 — Install nginx
```bash
sudo apt update
sudo apt install nginx -y
sudo systemctl enable nginx
sudo systemctl start nginx
sudo systemctl status nginx
```

### Step 6 — Create custom web page
```bash
sudo nano /var/www/html/index.html
```

Content:
```html
<!DOCTYPE html>
<html>
<head><title>SEC-350 Web Server</title></head>
<body>
<h1>Michael's Web Server</h1>
<p>SEC-350 | nginx01-michael | DMZ: 172.16.50.3</p>
</body>
</html>
```

### Step 7 — Verify
```bash
curl http://172.16.50.3
# From wks01 browser:    http://172.16.50.3
# From traveler browser: http://10.0.17.125
```

### Step 8 — Install Wazuh agent

Wazuh dashboard on mgmt01 > Deploy New Agent > Ubuntu > amd64 > Manager IP: 172.16.200.10. Copy and run the generated command, then:
```bash
sudo nano /var/ossec/etc/ossec.conf
# Verify <address> is set to 172.16.200.10

sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

---

## Phase 3 — Configure dhcp01 (Ubuntu LAN DHCP Server)

### Step 1 — Proxmox

Verify dhcp01's network adapter is on the SEC350-LAN bridge.

### Step 2 — Set static IP via netplan
```bash
sudo nano /etc/netplan/50-cloud-init.yaml
```

Content:
```yaml
network:
  version: 2
  ethernets:
    ens18:
      addresses: [172.16.150.200/24]
      routes:
        - to: default
          via: 172.16.150.2
      nameservers:
        addresses: [172.16.150.2]
```
```bash
sudo netplan apply
```

### Step 3 — Hostname, sudo user, disable firewall
```bash
sudo hostnamectl set-hostname dhcp01-michael
sudo adduser michael
sudo usermod -aG sudo michael
sudo ufw disable
sudo systemctl disable ufw
```

### Step 4 — Install and configure DHCP server
```bash
sudo apt update
sudo apt install isc-dhcp-server -y

sudo nano /etc/dhcp/dhcpd.conf
```

Add this subnet block:
```
subnet 172.16.150.0 netmask 255.255.255.0 {
  range 172.16.150.100 172.16.150.150;
  option routers 172.16.150.2;
  option domain-name-servers 172.16.150.2;
  option domain-name "example.org";
  default-lease-time 600;
  max-lease-time 7200;
}
```

### Step 5 — Set listening interface
```bash
sudo nano /etc/default/isc-dhcp-server
# Set: INTERFACESv4="ens18"
# run 'ip a' first to confirm interface name
```

### Step 6 — Start and verify
```bash
sudo systemctl enable isc-dhcp-server
sudo systemctl start isc-dhcp-server
sudo systemctl status isc-dhcp-server
```

### Step 7 — Switch wks01 to DHCP and verify
```powershell
ipconfig /release
ipconfig /renew
ipconfig /all
# IP should be in 172.16.150.100-150 range
# Gateway: 172.16.150.2
```

### Step 8 — Install Wazuh agent
```bash
# Wazuh dashboard > Deploy New Agent > Ubuntu > amd64 > Manager: 172.16.200.10
# Run the generated command, then:
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

---

## Phase 4 — Configure Traveler (Windows WAN)

### Step 1 — Proxmox

Verify traveler's adapter is on SEC350-WAN bridge. Set static IP from assignment sheet. Gateway and DNS = 10.0.17.2. Create named admin user and set hostname.

### Step 2 — Test nginx01 via edge01 WAN IP
```powershell
curl http://10.0.17.125
```

### Step 3 — Generate SSH keypair
```powershell
ssh-keygen -t rsa -b 4096 -C "jump-key"
# Accept default path

# View the public key:
cat C:\Users\michael\.ssh\id_rsa.pub
```

### Step 4 — Copy public key to jump
```powershell
# Method A — one-liner:
type C:\Users\michael\.ssh\id_rsa.pub | ssh michael@10.0.17.125 "cat > ~/.ssh/authorized_keys"
```
```bash
# Method B — manual on jump:
mkdir -p ~/.ssh
chmod 700 ~/.ssh
nano ~/.ssh/authorized_keys
# Paste the public key, save
chmod 600 ~/.ssh/authorized_keys
```

### Step 5 — Fix permissions and enable PubkeyAuthentication on jump
```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys

sudo nano /etc/ssh/sshd_config
# Change: #PubkeyAuthentication yes
# To:      PubkeyAuthentication yes

sudo systemctl restart ssh
```

### Step 6 — Test login from traveler
```powershell
ssh michael@10.0.17.125
# Should log straight in with no prompt
# If you get REMOTE HOST IDENTIFICATION HAS CHANGED:
del C:\Users\michael\.ssh\known_hosts
```

> **WARNING:** Copy `id_rsa.pub` not `id_rsa`. The only difference is the `.pub` extension.

---

## Phase 5 — Verification Checklist

| Done | Requirement | Verify with |
|---|---|---|
| [ ] | All systems have correct hostname | `hostname` on each VM |
| [ ] | All Linux systems have named sudo user michael | `id michael` on each Linux VM |
| [ ] | nginx01 and dhcp01 have no host firewall | `sudo ufw status` → inactive |
| [ ] | wks01 surfs the web | browse champlain.edu from wks01 |
| [ ] | mgmt01 surfs the web | browse champlain.edu from mgmt01 |
| [ ] | wks01 navigates to nginx01 | `http://172.16.50.3` from wks01 |
| [ ] | mgmt01 navigates to nginx01 | `http://172.16.50.3` from mgmt01 |
| [ ] | mgmt01 SSH to nginx01 | `ssh michael@172.16.50.3` from mgmt01 |
| [ ] | nginx01 Wazuh agent active | Wazuh dashboard → Active |
| [ ] | dhcp01 Wazuh agent active | Wazuh dashboard → Active |
| [ ] | nginx01 has custom web page | `curl http://172.16.50.3` |
| [ ] | traveler reaches nginx01 via edge01 WAN IP | `http://10.0.17.125` from traveler |
| [ ] | traveler SSH key-based auth to jump | `ssh michael@10.0.17.125` (no password) |
| [ ] | wks01 gets DHCP address in .100-.150 range | `ipconfig /all` on wks01 |

---

## Troubleshooting

| Problem | Fix |
|---|---|
| ufw active on nginx01/dhcp01 | `sudo ufw disable && sudo systemctl disable ufw` |
| wks01 still on static IP | `ipconfig /release` then `ipconfig /renew` |
| Wazuh agent not active | `sudo systemctl start wazuh-agent` |
| nginx01 showing default page | `sudo nano /var/www/html/index.html` |
| Traveler can't reach nginx01 | Check NAT dest rule 10 AND WAN-to-DMZ rule 10 |
| SSH key auth fails — still asks password | `chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys` |
| PubkeyAuthentication not working | Uncomment `PubkeyAuthentication yes` in `/etc/ssh/sshd_config` |
| Copied wrong key to authorized_keys | `type id_rsa.pub \| ssh michael@IP "cat > ~/.ssh/authorized_keys"` |
| Wazuh agents blocked by firewall | DMZ-to-LAN rule 10: tcp 1514-1515 to 172.16.200.10 |
| LAN clients can't browse web | LAN-to-WAN rule 1 must be `action accept` |
| DNS not resolving on Ubuntu VM | Check `nameservers` block in `/etc/netplan/50-cloud-init.yaml` |
| apt install fails — can't fetch archives | Check DMZ-to-WAN rule allows source IP, then `sudo apt update` |
| Wrong interface in firewall zone | `show firewall zone` — verify eth0=WAN, eth1=LAN, eth2=DMZ |
| Debug firewall drops | `tail -f /var/log/messages \| grep 'default-D'` |
| REMOTE HOST IDENTIFICATION HAS CHANGED | `del C:\Users\michael\.ssh\known_hosts` on traveler |
| VyOS reset to factory defaults | `configure` > `load /opt/vyatta/etc/config.boot.default` > `commit` > `save` |