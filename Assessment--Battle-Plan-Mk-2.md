# SEC-350 Practical Assessment — Complete Guide

---

## Read First

- Open internet and open notes only. No communication with other students.
- FW Rule Descriptions are **mandatory** on every rule.
- New VMs reuse the IPs of the systems they replace — check the Canvas IP spreadsheet.
- Do not work serially — configure multiple systems in parallel.
- Verify every VM's network adapter in Proxmox before starting.
- Use logs and TCPDump on firewall devices to debug.

---

## Default Credentials

| System | Type | Username | Password |
|---|---|---|---|
| edge01 | VyOS Firewall | vyos | Ch@mpl@1n!25 |
| nginx, dhcp | Linux Ubuntu | champuser | Ch@mpl@1n!25 |
| traveler | Windows | champuser | Ch@mpl@1n!25 |

---

## Network Topology

| VM | Zone | IP | Replaces |
|---|---|---|---|
| edge01 (VyOS) | eth0=WAN / eth1=DMZ / eth2=LAN | Same WAN IP as fw01 / 172.16.50.2 / 172.16.150.2 | fw01 |
| nginx (Ubuntu) | DMZ | 172.16.50.3/29 | web01 |
| jump (Ubuntu) | DMZ | 172.16.50.4/29 | jump (keep existing) |
| dhcp (Ubuntu) | LAN | Pick unused IP in 172.16.150.0/24 | new |
| traveler (Windows) | WAN | Same WAN IP as rw01 | rw01 |
| wks01 (Windows) | LAN | DHCP (.100-.150) | existing |
| mgmt01 (Xubuntu) | LAN | 172.16.150.10/24 | existing |
| wazuh (Ubuntu) | MGMT | 172.16.200.10/28 | existing |

> **WARNING:** edge01 eth1/eth2 mapping may differ from fw01. Verify adapter order in Proxmox before pasting commands. The assessment diagram shows eth1=DMZ and eth2=LAN. Swap throughout if your Proxmox wiring differs.

---

## Deliverables Summary

| # | Task | Where |
|---|---|---|
| 1 | nginx: id command (sudo group) + ping champlain.edu | nginx console — BEFORE firewall zones |
| 2 | Traveler: curl edge01 WAN IP hitting nginx, show hostname and named user | traveler PowerShell |
| 3 | Wazuh: invalid SSH login attempt to nginx | mgmt01 Wazuh dashboard |
| 4 | mgmt01: SSH session into nginx | mgmt01 terminal |
| 5 | edge01 logs: DMZ-to-WAN drop, TCP DPT=443, dest = champlain.edu IP | edge01 console |
| 6 | wks01: ipconfig /all showing DHCP lease from dhcp | wks01 |
| 7 | Wazuh: invalid SSH login attempt to dhcp | mgmt01 Wazuh dashboard |
| 8 | Traveler: passwordless SSH into jump via RSA keypair | traveler PowerShell |
| 9 | wks01: browse to nginx | wks01 browser |
| 10 | GitHub link to edge01 config | GitHub |

---

## Phase 1 — Configure edge01 (VyOS Firewall)

> **NOTE:** Do all routing, NAT, and DNS steps first. Verify connectivity end to end before adding zones and firewall rules.

> **NOTE:** On edge01's first power up you may see a boot config overwrite error — this is normal.

### Step 1 — Add interfaces in Proxmox

In Proxmox open edge01 Hardware tab. Verify three network adapters exist — one each for WAN, DMZ, and LAN bridges. Add a third if missing.

### Step 2 — Set hostname
```
configure
set system host-name edge01-michael
commit
save
exit
```

### Step 3 — Delete DHCP and configure interfaces
```
configure
delete interfaces ethernet eth0 address dhcp
delete interfaces ethernet eth1 address dhcp
commit

set interfaces ethernet eth0 description 'SEC350-WAN'
set interfaces ethernet eth1 description 'DMZ'
set interfaces ethernet eth2 description 'LAN'

# Replace WAN IP with YOUR assigned IP from Canvas spreadsheet
set interfaces ethernet eth0 address 'YOUR_WAN_IP/24'
set interfaces ethernet eth1 address '172.16.50.2/29'
set interfaces ethernet eth2 address '172.16.150.2/24'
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
set nat destination rule 10 description 'HTTP->NGINX'
set nat destination rule 10 destination port '80'
set nat destination rule 10 inbound-interface name 'eth0'
set nat destination rule 10 protocol 'tcp'
set nat destination rule 10 translation address '172.16.50.3'
set nat destination rule 10 translation port '80'

set nat destination rule 20 description 'SSH->JUMP'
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
set service dns forwarding allow-from '172.16.200.0/28'
set service dns forwarding system
commit
save
```

### Step 8 — RIP
```
set protocols rip interface eth2
set protocols rip network '172.16.50.0/29'
commit
save
# You may need to restart fw-mgmt for RIP to establish
```

### Step 9 — Restrict SSH to LAN interface only
```
set service ssh listen-address '172.16.150.2'
commit
save
```

### Step 10 — Firewall zones

> **WARNING:** Only do this after all connectivity is verified. Ping and curl everything first.
```
set firewall zone WAN
set firewall zone DMZ
set firewall zone LAN
set firewall zone WAN member interface 'eth0'
set firewall zone DMZ member interface 'eth1'
set firewall zone LAN member interface 'eth2'
commit
save
```

### Step 11 — Firewall rule sets

> **WARNING:** Rule descriptions are mandatory on every rule.
```
# DMZ-to-LAN
set firewall ipv4 name DMZ-to-LAN default-action 'drop'
set firewall ipv4 name DMZ-to-LAN default-log
set firewall ipv4 name DMZ-to-LAN rule 1 action 'accept'
set firewall ipv4 name DMZ-to-LAN rule 1 description 'Allow established and related'
set firewall ipv4 name DMZ-to-LAN rule 1 protocol 'all'
set firewall ipv4 name DMZ-to-LAN rule 1 state 'established'
set firewall ipv4 name DMZ-to-LAN rule 1 state 'related'
set firewall ipv4 name DMZ-to-LAN rule 10 action 'accept'
set firewall ipv4 name DMZ-to-LAN rule 10 description 'Wazuh agent communications with Wazuh server'
set firewall ipv4 name DMZ-to-LAN rule 10 destination address '172.16.200.10'
set firewall ipv4 name DMZ-to-LAN rule 10 destination port '1514-1515'
set firewall ipv4 name DMZ-to-LAN rule 10 protocol 'tcp'

# DMZ-to-WAN
# NOTE: nginx must NOT be able to initiate WAN connections (Deliverable 5 tests this)
# Only jump (172.16.50.4) is allowed outbound. Established/related handles return traffic.
set firewall ipv4 name DMZ-to-WAN default-action 'drop'
set firewall ipv4 name DMZ-to-WAN default-log
set firewall ipv4 name DMZ-to-WAN rule 1 action 'accept'
set firewall ipv4 name DMZ-to-WAN rule 1 description 'Allow established and related'
set firewall ipv4 name DMZ-to-WAN rule 1 protocol 'all'
set firewall ipv4 name DMZ-to-WAN rule 1 state 'established'
set firewall ipv4 name DMZ-to-WAN rule 1 state 'related'
set firewall ipv4 name DMZ-to-WAN rule 10 action 'accept'
set firewall ipv4 name DMZ-to-WAN rule 10 description 'Allow jump outbound WAN access'
set firewall ipv4 name DMZ-to-WAN rule 10 source address '172.16.50.4'

# LAN-to-DMZ
set firewall ipv4 name LAN-to-DMZ default-action 'drop'
set firewall ipv4 name LAN-to-DMZ default-log
set firewall ipv4 name LAN-to-DMZ rule 1 action 'accept'
set firewall ipv4 name LAN-to-DMZ rule 1 description 'Allow established and related'
set firewall ipv4 name LAN-to-DMZ rule 1 protocol 'all'
set firewall ipv4 name LAN-to-DMZ rule 1 state 'established'
set firewall ipv4 name LAN-to-DMZ rule 1 state 'related'
set firewall ipv4 name LAN-to-DMZ rule 10 action 'accept'
set firewall ipv4 name LAN-to-DMZ rule 10 description 'HTTP from LAN to nginx'
set firewall ipv4 name LAN-to-DMZ rule 10 destination address '172.16.50.3'
set firewall ipv4 name LAN-to-DMZ rule 10 destination port '80'
set firewall ipv4 name LAN-to-DMZ rule 10 protocol 'tcp'
set firewall ipv4 name LAN-to-DMZ rule 20 action 'accept'
set firewall ipv4 name LAN-to-DMZ rule 20 description 'SSH from mgmt01 to all DMZ hosts'
set firewall ipv4 name LAN-to-DMZ rule 20 destination port '22'
set firewall ipv4 name LAN-to-DMZ rule 20 protocol 'tcp'
set firewall ipv4 name LAN-to-DMZ rule 20 source address '172.16.150.10'
set firewall ipv4 name LAN-to-DMZ rule 30 action 'accept'
set firewall ipv4 name LAN-to-DMZ rule 30 description 'HTTP from LAN to jump'
set firewall ipv4 name LAN-to-DMZ rule 30 destination address '172.16.50.4'
set firewall ipv4 name LAN-to-DMZ rule 30 destination port '80'
set firewall ipv4 name LAN-to-DMZ rule 30 protocol 'tcp'
set firewall ipv4 name LAN-to-DMZ rule 40 action 'accept'
set firewall ipv4 name LAN-to-DMZ rule 40 description 'SSH from wks01 to jump'
set firewall ipv4 name LAN-to-DMZ rule 40 destination address '172.16.50.4'
set firewall ipv4 name LAN-to-DMZ rule 40 destination port '22'
set firewall ipv4 name LAN-to-DMZ rule 40 protocol 'tcp'
set firewall ipv4 name LAN-to-DMZ rule 40 source address '172.16.150.50'

# LAN-to-WAN
set firewall ipv4 name LAN-to-WAN default-action 'drop'
set firewall ipv4 name LAN-to-WAN default-log
set firewall ipv4 name LAN-to-WAN rule 1 action 'accept'
set firewall ipv4 name LAN-to-WAN rule 1 description 'Allow all LAN to WAN'
set firewall ipv4 name LAN-to-WAN rule 1 protocol 'all'
set firewall ipv4 name LAN-to-WAN rule 1 source address '172.16.150.0/24'

# WAN-to-DMZ
set firewall ipv4 name WAN-to-DMZ default-action 'drop'
set firewall ipv4 name WAN-to-DMZ default-log
set firewall ipv4 name WAN-to-DMZ rule 1 action 'accept'
set firewall ipv4 name WAN-to-DMZ rule 1 description 'Allow established and related'
set firewall ipv4 name WAN-to-DMZ rule 1 state 'established'
set firewall ipv4 name WAN-to-DMZ rule 1 state 'related'
set firewall ipv4 name WAN-to-DMZ rule 10 action 'accept'
set firewall ipv4 name WAN-to-DMZ rule 10 description 'HTTP from WAN to nginx'
set firewall ipv4 name WAN-to-DMZ rule 10 destination address '172.16.50.3'
set firewall ipv4 name WAN-to-DMZ rule 10 destination port '80'
set firewall ipv4 name WAN-to-DMZ rule 10 protocol 'tcp'
set firewall ipv4 name WAN-to-DMZ rule 20 action 'accept'
set firewall ipv4 name WAN-to-DMZ rule 20 description 'SSH from WAN to jump'
set firewall ipv4 name WAN-to-DMZ rule 20 destination address '172.16.50.4'
set firewall ipv4 name WAN-to-DMZ rule 20 destination port '22'
set firewall ipv4 name WAN-to-DMZ rule 20 protocol 'tcp'

# WAN-to-LAN
set firewall ipv4 name WAN-to-LAN default-action 'drop'
set firewall ipv4 name WAN-to-LAN default-log
set firewall ipv4 name WAN-to-LAN rule 1 action 'accept'
set firewall ipv4 name WAN-to-LAN rule 1 description 'Allow established and related'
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

## Phase 2 — Configure nginx (Ubuntu DMZ Web Server)

### Step 1 — Proxmox

Verify nginx's network adapter is on the SEC350-DMZ bridge.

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
```

### Step 3 — Hostname and sudo user
```bash
sudo hostnamectl set-hostname nginx-michael
sudo adduser michael
sudo usermod -aG sudo michael
```

### Step 4 — Disable host firewall
```bash
sudo ufw disable
sudo systemctl disable ufw
```

### Step 5 — Install nginx and create custom page
```bash
sudo apt update
sudo apt install nginx -y
sudo systemctl enable nginx
sudo systemctl start nginx

# Remove the default welcome page and create a custom one
sudo rm /etc/nginx/sites-enabled/default
sudo nano /var/www/html/index.html
```

Content:
```html
<!DOCTYPE html>
<html>
<head><title>SEC-350 Web Server</title></head>
<body>
<h1>Michael's Web Server</h1>
<p>SEC-350 | nginx-michael | DMZ: 172.16.50.3</p>
</body>
</html>
```
```bash
sudo systemctl restart nginx
```

---

## Deliverable 1

**On nginx — run BEFORE firewall zones are active:**
```bash
id
ping -c 1 champlain.edu
```

Screenshot must show the named user is a member of the sudo group and ping resolves and succeeds.

---

## Phase 3 — Configure Traveler (Windows WAN)

### Step 1 — Proxmox

Verify traveler's adapter is on the SEC350-WAN bridge. Set static IP to the same IP rw01 was using (from Canvas spreadsheet). Gateway and DNS = 10.0.17.2.

### Step 2 — Rename computer and create named user

Rename the computer to `traveler-michael` via Settings > System > About > Rename this PC. Create a named administrator account.

---

## Deliverable 2

**On traveler PowerShell — after edge01 port forwarding is configured:**
```powershell
whoami
hostname
curl http://YOUR_EDGE01_WAN_IP
```

Screenshot must show: named user, correct hostname, and curl returning nginx's custom page content.

---

## Phase 4 — nginx Wazuh Agent

### Step 1 — Delete the old web01 agent from Wazuh

On mgmt01, open the Wazuh dashboard > Agents > find web01 agent > click the gear icon > Delete agent.

### Step 2 — Install Wazuh agent on nginx

Wazuh dashboard > Deploy New Agent > Ubuntu > amd64 > Manager IP: 172.16.200.10 > copy and run the generated command on nginx.
```bash
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

### Step 3 — Generate the Wazuh security event

**From mgmt01 terminal — SSH to nginx with an invalid user:**
```bash
ssh eviluser@172.16.50.3
# Let it fail and be denied
```

---

## Deliverable 3

On mgmt01, open the Wazuh dashboard > Modules > nginx agent > Security events. Find the event showing `sshd: Attempt to login using a non-existent user` with `data.srcuser = eviluser`.

Screenshot must show the Wazuh event with the invalid username highlighted.

---

## Deliverable 4

**From mgmt01 terminal — SSH to nginx with the named user:**
```bash
ssh michael@172.16.50.3
hostname
```

Screenshot must show the mgmt01 Proxmox console name and the successful SSH session on nginx.

---

## Deliverable 5 — DMZ to WAN Drop

**On nginx — attempt to curl champlain.edu over HTTPS:**
```bash
curl https://champlain.edu
# This should hang or fail — nginx cannot initiate WAN connections
```

**On edge01 in a second window — watch the firewall log:**
```bash
tail -f /var/log/messages | grep -i default
```

Screenshot must show both: the curl hanging on nginx AND the edge01 log showing `DMZ-to-WAN-default-D` with `PROTO=TCP` and `DPT=443`.

---

## Phase 5 — Configure dhcp (Ubuntu LAN DHCP Server)

### Step 1 — Proxmox

Verify dhcp's network adapter is on the SEC350-LAN bridge.

### Step 2 — Set static IP via netplan
```bash
sudo nano /etc/netplan/50-cloud-init.yaml
```

Content (pick any unused IP outside the pool range):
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

---

## Deliverable 6

**On wks01 — switch to DHCP and verify:**
```powershell
ipconfig /release
ipconfig /renew
ipconfig /all
```

Screenshot must show DHCP Enabled = Yes, IP in 172.16.150.100-150 range, Default Gateway = 172.16.150.2, DHCP Server = 172.16.150.200.

---

## Phase 6 — dhcp Wazuh Agent

Install Wazuh agent on dhcp using the same process as nginx.

Wazuh dashboard > Deploy New Agent > Ubuntu > amd64 > Manager IP: 172.16.200.10 > copy and run the generated command.
```bash
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

---

## Deliverable 7

**From mgmt01 terminal — SSH to dhcp with an invalid user:**
```bash
ssh eviluser@172.16.150.200
# Let it fail
```

On mgmt01, open Wazuh dashboard > Modules > dhcp agent > Security events. Find the failed login event.

Screenshot must show the Wazuh security event with `agent.name = dhcp01-michael` and `data.srcuser = eviluser`.

---

## Phase 7 — Traveler SSH Key Auth to jump

### Step 1 — Generate keypair on traveler PowerShell
```powershell
ssh-keygen -t rsa -b 4096 -C "jump-key"
# Accept default path
# Passphrase optional

# View the PUBLIC key:
cat C:\Users\michael\.ssh\id_rsa.pub
```

### Step 2 — Copy public key to jump
```powershell
# Method A — one-liner:
type C:\Users\michael\.ssh\id_rsa.pub | ssh michael@YOUR_EDGE01_WAN_IP "cat > ~/.ssh/authorized_keys"
# This goes via edge01 WAN IP which port forwards port 22 to jump
```
```bash
# Method B — manual on jump via Proxmox console:
mkdir -p ~/.ssh
chmod 700 ~/.ssh
nano ~/.ssh/authorized_keys
# Paste the public key, save
chmod 600 ~/.ssh/authorized_keys
```

### Step 3 — Fix permissions and enable PubkeyAuthentication on jump
```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys

sudo nano /etc/ssh/sshd_config
# Change: #PubkeyAuthentication yes
# To:      PubkeyAuthentication yes

sudo systemctl restart ssh
```

---

## Deliverable 8

**From traveler PowerShell — passwordless SSH to jump:**
```powershell
ssh michael-jump@YOUR_EDGE01_WAN_IP
# Should log straight in with no password prompt
hostname
```

Screenshot must show traveler's Proxmox console name and the successful passwordless SSH session on jump.

> **WARNING:** Copy `id_rsa.pub` not `id_rsa`. The only difference is the `.pub` extension.

> **WARNING:** If you get `REMOTE HOST IDENTIFICATION HAS CHANGED`: `del C:\Users\michael\.ssh\known_hosts`

---

## Deliverable 9

**On wks01 — browse to nginx:**

Open browser and navigate to `http://172.16.50.3`

Screenshot must show the wks01 Proxmox console name and the browser displaying nginx's custom page.

---

## Deliverable 10 — edge01 Config on GitHub

**On edge01 — export config:**
```
show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack"
```

Copy the output into a file in your GitHub tech journal:
```
SEC350/edge01/edge01.config.assessment.txt
```
```bash
git add SEC350/edge01/edge01.config.assessment.txt
git commit -m "Assessment: edge01 final config"
git push
```

Submit the raw GitHub link to the file.

---

## Verification Checklist

| Done | Requirement | How to verify |
|---|---|---|
| [ ] | All systems have correct hostname | `hostname` on each VM |
| [ ] | All Linux systems have named sudo user michael | `id michael` on each VM |
| [ ] | nginx and dhcp have no host firewall | `sudo ufw status` → inactive |
| [ ] | nginx serves custom page | `curl http://172.16.50.3` |
| [ ] | wks01 surfs the web | browse champlain.edu from wks01 |
| [ ] | mgmt01 surfs the web | browse champlain.edu from mgmt01 |
| [ ] | wks01 browses to nginx | `http://172.16.50.3` from wks01 browser |
| [ ] | mgmt01 browses to nginx | `http://172.16.50.3` from mgmt01 browser |
| [ ] | mgmt01 SSHes to nginx | `ssh michael@172.16.50.3` from mgmt01 |
| [ ] | mgmt01 SSHes to jump | `ssh michael@172.16.50.4` from mgmt01 |
| [ ] | nginx Wazuh agent active | Wazuh dashboard → Active |
| [ ] | dhcp Wazuh agent active | Wazuh dashboard → Active |
| [ ] | traveler reaches nginx via edge01 WAN IP | `curl http://YOUR_WAN_IP` from traveler |
| [ ] | traveler SSHes to jump via edge01 WAN IP | `ssh michael-jump@YOUR_WAN_IP` no password |
| [ ] | nginx CANNOT reach WAN (curl https fails) | `curl https://champlain.edu` on nginx hangs |
| [ ] | wks01 gets DHCP address .100-.150 | `ipconfig /all` on wks01 |
| [ ] | All firewall rules have descriptions | `show firewall ipv4` on edge01 |
| [ ] | edge01 config pushed to GitHub | Raw link accessible |

---

## Troubleshooting

| Problem | Fix |
|---|---|
| ufw active on nginx/dhcp | `sudo ufw disable && sudo systemctl disable ufw` |
| wks01 still on static IP | `ipconfig /release` then `ipconfig /renew` |
| Wazuh agent not active | `sudo systemctl start wazuh-agent` |
| nginx showing default page | Delete `/etc/nginx/sites-enabled/default` then `sudo systemctl restart nginx` |
| Traveler can't reach nginx | Check NAT dest rule 10 AND WAN-to-DMZ rule 10 |
| SSH key auth fails | `chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys` |
| PubkeyAuthentication not working | Uncomment `PubkeyAuthentication yes` in `/etc/ssh/sshd_config` then restart ssh |
| Copied wrong key to authorized_keys | `type id_rsa.pub \| ssh michael@IP "cat > ~/.ssh/authorized_keys"` |
| Wazuh agents blocked | DMZ-to-LAN rule 10: tcp 1514-1515 to 172.16.200.10 |
| LAN can't browse web | LAN-to-WAN rule 1 must be `action accept` |
| DNS not resolving on Ubuntu | Check `nameservers` block in `/etc/netplan/50-cloud-init.yaml` |
| apt install fails | Check DMZ-to-WAN allows jump source IP, then `sudo apt update` |
| Wrong interface in zone | `show firewall zone` — verify eth0=WAN, eth1=DMZ, eth2=LAN |
| Debug firewall drops | `tail -f /var/log/messages \| grep 'default-D'` |
| REMOTE HOST IDENTIFICATION HAS CHANGED | `del C:\Users\michael\.ssh\known_hosts` on traveler |
| VyOS reset to defaults | `configure` > `load /opt/vyatta/etc/config.boot.default` > `commit` > `save` |
| fw-mgmt RIP not working | Restart fw-mgmt after configuring RIP on edge01 |
| Rule descriptions missing | Every rule needs a `description` — graded requirement |