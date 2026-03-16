## Deliverable 1 — fw01 Config Backup

**On mgmt01 — SSH into fw01:**
```bash
ssh michael@172.16.150.2
```

**On fw01 — run the export command and copy the output:**
```
show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack"
```

**Then on GitHub — paste the copied output directly into a code block in your wiki/tech journal:**
```
< paste fw01 output here >
```

---

## Deliverable 2 — nginx Web Server

**On fw01 — allow jump WAN access and fix WAN-to-DMZ rule 20:**
```
configure
set firewall ipv4 name DMZ-to-WAN rule 10 action 'accept'
set firewall ipv4 name DMZ-to-WAN rule 10 source address '172.16.50.4'
set firewall ipv4 name WAN-to-DMZ rule 20 destination address '172.16.50.4'
set firewall ipv4 name WAN-to-DMZ rule 20 destination port '22'
set firewall ipv4 name WAN-to-DMZ rule 20 protocol 'tcp'
set firewall ipv4 name LAN-to-DMZ rule 30 action 'accept'
set firewall ipv4 name LAN-to-DMZ rule 30 destination address '172.16.50.4'
set firewall ipv4 name LAN-to-DMZ rule 30 destination port '80'
set firewall ipv4 name LAN-to-DMZ rule 30 protocol 'tcp'
commit
save
```

**On jump — install and configure nginx:**
```bash
sudo apt update
sudo apt install nginx -y
sudo systemctl enable nginx
sudo systemctl start nginx
sudo nano /var/www/html/index.html
```

**index.html content:**
```html
<!DOCTYPE html>
<html>
<head>
    <title>SEC-350 Web Server</title>
</head>
<body>
    <h1>Michael's Web Server</h1>
    <p>SEC-350 | jump01-michael | DMZ: 172.16.50.4</p>
</body>
</html>
```

**Verify from jump:**
```bash
curl http://172.16.50.4
```

**Verify from mgmt01:**
```bash
curl http://172.16.50.4
```

---

## Deliverable 3 — SSH Key-Based Auth from wks01 to jump

**On fw01 — allow wks01 SSH to jump:**
```
configure
set firewall ipv4 name LAN-to-DMZ rule 40 action 'accept'
set firewall ipv4 name LAN-to-DMZ rule 40 destination address '172.16.50.4'
set firewall ipv4 name LAN-to-DMZ rule 40 destination port '22'
set firewall ipv4 name LAN-to-DMZ rule 40 protocol 'tcp'
set firewall ipv4 name LAN-to-DMZ rule 40 source address '172.16.150.50'
commit
save
```

**On wks01 PowerShell — generate keypair:**
```powershell
ssh-keygen.exe -t rsa -C "jump-key"
```

**On wks01 PowerShell — copy **public** key to jump:**
```powershell
type C:\Users\michael\.ssh\id_rsa.pub | ssh michael@172.16.50.4 "cat > ~/.ssh/authorized_keys"
```

**On jump — fix permissions and enable PubkeyAuthentication:**
```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
sudo nano /etc/ssh/sshd_config
```

Change this line:
```
#PubkeyAuthentication yes
```
To:
```
PubkeyAuthentication yes
```

Then restart ssh:
```bash
sudo systemctl restart ssh
```

**On wks01 PowerShell — test passwordless login:**
```powershell
ssh michael@172.16.50.4
```