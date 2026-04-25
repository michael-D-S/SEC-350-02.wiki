## Server Installation

### Install Wazuh Server

Run the all-in-one installation script on your Wazuh server:
```bash
curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i
```

**Flags:**
- `-a`: All-in-one installation (manager + indexer + dashboard)
- `-i`: Ignore minimum hardware requirements (2 CPU, 4GB RAM)

**Installation time**: 20-30 minutes

### Save Credentials

At the end of installation, note the output:
```
You can access the web interface https://<wazuh-dashboard-ip>
User: admin
Password: <randomly-generated-password>
```

⚠️ **Save this password immediately** - it requires configuration file edits to change later.

### Access Dashboard

From a browser on mgmt01:
1. Navigate to `https://<wazuh-server-ip>`
2. Accept SSL certificate warning
3. Login with `admin` and the saved password

---

## Agent Configuration

### Create Agent Group

1. In Wazuh dashboard: **Management → Groups**
2. Click "Add new group"
3. Name: `linux`
4. Save

### Deploy Agent

**Generate deployment commands:**
1. Go to **Agents → Deploy new agent**
2. Configure:
   - **OS**: Red Hat/CentOS
   - **Version**: CentOS 6 or higher
   - **Architecture**: x86_64
   - **Server address**: 172.16.200.10
   - **Agent group**: Linux
3. Copy the generated commands

**Install on web01:**
```bash
# Install prerequisite
sudo yum install -y chkconfig

# Paste the Wazuh-generated commands here (example below)
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | gpg --import

cat > /etc/yum.repos.d/wazuh.repo << EOF
[wazuh]
gpgcheck=1
gpgkey=https://packages.wazuh.com/key/GPG-KEY-WAZUH
enabled=1
name=EL-\$releasever - Wazuh
baseurl=https://packages.wazuh.com/4.x/yum/
protect=1
EOF

WAZUH_MANAGER='172.16.200.10' WAZUH_AGENT_GROUP='linux' yum install wazuh-agent -y

# Start and enable the agent
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

**Verify:**
```bash
sudo systemctl status wazuh-agent
```

Check the dashboard under **Agents** - web01 should appear as "Active" within 1-2 minutes.

---

## Agent File Locations

### Base Directory

All Wazuh agent files are located under:
```bash
/var/ossec/
```

### Directory Structure
```
/var/ossec/
├── bin/              # Agent executables and control scripts
├── etc/              # Configuration files
│   └── ossec.conf    # Main agent configuration
├── logs/             # Agent logs
│   └── ossec.log     # Main log file
├── queue/            # Message queues for server communication
├── var/              # Runtime files and process IDs
│   └── run/          # PID files
├── wodles/           # Wazuh modules (vulnerability detection, etc.)
└── ruleset/          # Local copy of detection rules
```

### Key Files

**Main configuration:**
```bash
/var/ossec/etc/ossec.conf
```

View configuration:
```bash
sudo cat /var/ossec/etc/ossec.conf
```

**Agent logs:**
```bash
/var/ossec/logs/ossec.log
```

View logs in real-time:
```bash
sudo tail -f /var/ossec/logs/ossec.log
```

**Key executables:**
```bash
/var/ossec/bin/wazuh-control      # Start/stop/restart agent
/var/ossec/bin/agent-auth         # Agent authentication
/var/ossec/bin/manage_agents      # Agent management utility
```

### Configuration File Structure

The `ossec.conf` file contains:
- **Server connection settings** - IP address and port of Wazuh manager
- **Log collection paths** - Which logs to monitor
- **File integrity monitoring** - Files/directories to watch
- **Rootkit detection settings**
- **Security configuration assessment**

Example snippet from ossec.conf:
```xml
<client>
  <server>
    <address>172.16.200.10</address>
    <port>1514</port>
    <protocol>tcp</protocol>
  </server>
</client>
```

### Exploring the Directory

List all agent directories:
```bash
sudo ls -la /var/ossec/
```

List configuration files:
```bash
sudo ls -la /var/ossec/etc/
```

List agent binaries:
```bash
sudo ls -la /var/ossec/bin/
```

Check current agent status:
```bash
sudo /var/ossec/bin/wazuh-control status
```

---

## Summary

- **Server installation**: Single command installs manager, indexer, and dashboard
- **Agent deployment**: Generated commands from dashboard simplify installation
- **All agent files**: Located under `/var/ossec/`
- **Main config**: `/var/ossec/etc/ossec.conf`
- **Logs**: `/var/ossec/logs/ossec.log`

<!-- Wazuh Web loging -->
<!-- https://<wazuh-dashboard-ip>
User: admin
Password: 6+p1Gk5f23UQYvpG6?SPOHaP8.kNlfXL -->
