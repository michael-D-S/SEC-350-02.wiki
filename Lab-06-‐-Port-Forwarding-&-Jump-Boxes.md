## Table of Contents
- [Netplan Configuration](#netplan-configuration)
- [Port Forwarding & Firewall Adjustments (VyOS)](#port-forwarding--firewall-adjustments-vyos)
- [Creating a Passwordless User on Linux](#creating-a-passwordless-user-on-linux)
- [Key-Based SSH to the Jump Box](#key-based-ssh-to-the-jump-box)
- [Wazuh Agent Installation on Jump](#wazuh-agent-installation-on-jump)
---

## Netplan Configuration

### Overview
Netplan is the default network configuration tool for Ubuntu 20.04+. It uses YAML files to define network settings, which are then passed to a backend renderer (typically `systemd-networkd` or `NetworkManager`).

### Configuration File Location
`/etc/netplan/00-installer-config.yaml`

### Setting a Static IP Address
```yaml
network:
  ethernets:
    ens18:
      addresses: [172.16.50.4/29]
      routes:
        - to: default
          via: 172.16.50.2
      nameservers:
        addresses: [172.16.150.10]
  version: 2
```

> **Note:** The `gateway4` key is deprecated in newer versions of Netplan. Use the `routes` block with `to: default` instead.

### Applying Configuration
```bash
sudo netplan apply
```

To debug issues:
```bash
sudo netplan --debug apply
```

### Common Warnings and Fixes

**Warning: Permissions Too Open**
```bash
sudo chmod 600 /etc/netplan/00-installer-config.yaml
```

**Warning: gateway4 Deprecated**

Replace `gateway4: x.x.x.x` with:
```yaml
routes:
  - to: default
    via: x.x.x.x
```

### Verifying Configuration
```bash
ip a
ip route show
```

### Notes
- Always run `sudo netplan apply` after making changes
- Use `ip a` to confirm your interface name before editing the config
- In a `/29` subnet usable hosts are `.1` through `.6` — verify your `via:` IP matches the actual firewall DMZ interface IP, not just an assumed `.1`

---

## Port Forwarding & Firewall Adjustments (VyOS)

### Overview
NAT destination rules (port forwarding) allow external traffic hitting the WAN interface to be redirected to internal hosts without exposing the internal network structure. This replaces the need for static routes on external machines.

### Network Reference
| Interface | Zone | Network |
|-----------|------|---------|
| eth0 | WAN | 10.0.17.0/24 |
| eth1 | LAN | 172.16.150.0/24 |
| eth2 | DMZ | 172.16.50.0/29 |

### Port Forward HTTP (Port 80) → web01
configure
set nat destination rule 10 description 'HTTP->WEB01'
set nat destination rule 10 destination port 80
set nat destination rule 10 inbound-interface name eth0
set nat destination rule 10 protocol tcp
set nat destination rule 10 translation address 172.16.50.3
set nat destination rule 10 translation port 80
commit
save

### Port Forward SSH (Port 22) → jump
configure
set nat destination rule 20 description 'SSH->JUMP'
set nat destination rule 20 destination port 22
set nat destination rule 20 inbound-interface name eth0
set nat destination rule 20 protocol tcp
set nat destination rule 20 translation address 172.16.50.4
set nat destination rule 20 translation port 22
commit
save

### LAN-to-DMZ: Allow mgmt01 to SSH any DMZ host
configure
set firewall name LAN-to-DMZ rule 20 action accept
set firewall name LAN-to-DMZ rule 20 description 'mgmt01 SSH to DMZ'
set firewall name LAN-to-DMZ rule 20 protocol tcp
set firewall name LAN-to-DMZ rule 20 destination port 22
set firewall name LAN-to-DMZ rule 20 source address 172.16.150.10
commit
save

### WAN-to-DMZ: Allow SSH to jump from WAN
configure
set firewall name WAN-to-DMZ rule 20 action accept
set firewall name WAN-to-DMZ rule 20 description 'SSH to jump'
set firewall name WAN-to-DMZ rule 20 protocol tcp
set firewall name WAN-to-DMZ rule 20 destination address 172.16.50.4
set firewall name WAN-to-DMZ rule 20 destination port 22
commit
save

### Restrict fw01 SSH to LAN Interface Only
configure
set service ssh listen-address 172.16.150.2
commit
save

### Verify Everything
show nat destination rules
show firewall name LAN-to-DMZ
show firewall name WAN-to-DMZ
show service ssh

---

## Creating a Passwordless User on Linux

### Overview
A passwordless user has no password set and cannot be logged into via password authentication. Access is only possible via SSH key, which eliminates the risk of brute-force password attacks.

### Create the Passwordless User
```bash
sudo adduser --disabled-password --gecos "" michael-jump
```
- `--disabled-password` — locks the password, no password auth possible
- `--gecos ""` — skips the interactive name/phone prompts

### Set Up SSH Key Authentication
```bash
sudo mkdir -p /home/michael-jump/.ssh
sudo chmod 700 /home/michael-jump/.ssh
sudo nano /home/michael-jump/.ssh/authorized_keys
# Paste the contents of ~/keys/jump-michael.pub from rw01
sudo chmod 600 /home/michael-jump/.ssh/authorized_keys
sudo chown -R michael-jump:michael-jump /home/michael-jump/.ssh
```

### Create a Privileged Admin User
```bash
sudo adduser michael
sudo usermod -aG sudo michael
```

### Verify
```bash
id michael-jump
# Should show NO privileged groups

id michael
# Should show groups include 27(sudo)
```

### Permission Reference
| Path | Permission | Reason |
|------|-----------|--------|
| `/home/user/.ssh` | `700` | Only owner can access |
| `/home/user/.ssh/authorized_keys` | `600` | Only owner can read/write |

> If permissions are too open, SSH will silently reject the key with no clear error message.

---

## Key-Based SSH to the Jump Box

### Overview
Key-based SSH uses a cryptographic key pair instead of a password. The private key stays on rw01, the public key lives on jump. Traffic flows: `rw01 → fw01 WAN IP (port 22) → NAT → jump (172.16.50.4)`.

### Generate a Dedicated Keypair on rw01
```bash
mkdir ~/keys
cd ~/keys
ssh-keygen -t ed25519 -f jump-michael -C "SSH key for jump box access"
# Enter a passphrase when prompted
```

### Copy the Public Key to Jump via mgmt01
Since mgmt01 can SSH directly into the DMZ, use it as a relay to avoid typing the key manually.

On rw01:
```bash
cat ~/keys/jump-michael.pub
# Copy the full output
```

From mgmt01, SSH to jump and paste the key:
```bash
ssh michael@172.16.50.4
sudo nano /home/michael-jump/.ssh/authorized_keys
# Paste the key, save and exit
```

### Connect from rw01
```bash
ssh -i ~/keys/jump-michael michael-jump@<fw01-WAN-IP>
```

> You will be prompted for your **key passphrase** — this is correct and expected. The user has no password; the passphrase unlocks the private key itself.

### Troubleshooting

**"No such user key" error** — check for path typo:
```bash
# Wrong
ssh -i ~key/jump-michael ...
# Correct
ssh -i ~/keys/jump-michael ...
```

**"Remote host identification has changed"** — clear the old fingerprint:
```bash
ssh-keygen -f "/home/michael/.ssh/known_hosts" -R "<fw01-WAN-IP>"
```

**"Permission denied (publickey)"** — check all of the following:
1. Correct key path specified with `-i`
2. `authorized_keys` contains the right public key
3. `.ssh/` is `700` and `authorized_keys` is `600`
4. NAT rule translates port 22 to `172.16.50.4` not another host

**"Destination Host Unreachable" from jump to its gateway** — verify fw01's actual DMZ interface IP:
show interfaces ethernet eth2
Update `via:` in netplan to match and run `sudo netplan apply`.

---

## Wazuh Agent Installation on Jump

### Overview
Jump has no direct internet access (DMZ-to-WAN is blocked). To install the Wazuh agent without opening that firewall rule, the package is downloaded to mgmt01 and SCP'd to jump.

### Step 1: Find Your Wazuh Server Version
```bash
sudo /var/ossec/bin/wazuh-control info
```
Or check the Wazuh dashboard under **Settings → About**. The agent version must match or be older than the server.

### Step 2: Download the Package on mgmt01
```bash
wget https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.x.x-1_amd64.deb
```
> **Tip:** Use the Wazuh dashboard to get the exact command — go to **Agents Management → Summary → Deploy new agent**, select Linux DEB amd64.

### Step 3: SCP the Package to Jump
```bash
scp wazuh-agent_4.x.x-1_amd64.deb michael@172.16.50.4:/tmp/
```

### Step 4: Install on Jump
```bash
ssh michael@172.16.50.4
sudo WAZUH_MANAGER='172.16.200.10' dpkg -i /tmp/wazuh-agent_4.x.x-1_amd64.deb
```

### Step 5: Enable and Start the Agent
```bash
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
sudo systemctl status wazuh-agent
```

### Step 6: Verify in Dashboard
Log into the Wazuh dashboard at `https://172.16.200.10`, go to **Agents Management → Summary**. Jump should appear as active with IP `172.16.50.4`.

---
