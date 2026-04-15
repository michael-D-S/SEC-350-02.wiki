## Overview
 
In this lab, I installed and configured Zeek on mgmt01 (renamed zeek-michael) to monitor network traffic in the DMZ and MGMT segments. Since promiscuous mode is not available in our Proxmox environment, traffic was captured using tcpdump on edge01 and fw-mgmt, then processed offline with Zeek.
 
---
 
## Network Configuration
 
mgmt01 was given two network interfaces — one for MGMT and one for DMZ. Configured using nmtui:
 
    ens18 - 172.16.200.13/28 (MGMT)
        Gateway: 172.16.200.2
        DNS: 172.16.200.11
    ens19 - 172.16.50.6/29 (DMZ)
 
Hostname was updated to zeek-michael:
 
    sudo hostnamectl set-hostname zeek-michael
 
---
 
## Firewall Changes (edge01)
 
Added a temporary wide-open DMZ-to-WAN rule to allow zeek to reach the internet for package installation:
 
    set firewall ipv4 name DMZ-to-WAN rule 20 action accept
    set firewall ipv4 name DMZ-to-WAN rule 20 description "Zeek temporary internet access"
    set firewall ipv4 name DMZ-to-WAN rule 20 source address 172.16.50.6
    commit
    save
 
Added a DMZ-to-WAN rule for NTP (UDP 123) for all DMZ hosts:
 
    set firewall ipv4 name DMZ-to-WAN rule 30 action accept
    set firewall ipv4 name DMZ-to-WAN rule 30 description "NTP for DMZ hosts"
    set firewall ipv4 name DMZ-to-WAN rule 30 destination port 123
    set firewall ipv4 name DMZ-to-WAN rule 30 protocol udp
    commit
    save
 
---
 
## NTP Installation
 
    sudo apt install ntp -y
    sudo systemctl enable ntp
    sudo systemctl start ntp
    ntpq -p
 
---
 
## Zeek Installation
 
Added the openSUSE repository for Ubuntu 22.04 and installed Zeek:
 
    echo 'deb http://download.opensuse.org/repositories/security:/zeek/xUbuntu_22.04/ /' | sudo tee /etc/apt/sources.list.d/security:zeek.list
    curl -fsSL https://download.opensuse.org/repositories/security:zeek/xUbuntu_22.04/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/zeek.gpg > /dev/null
    sudo apt update
    sudo apt install zeek -y
 
---
 
## Zeek Configuration
 
### node.cfg
 
Renamed the original node.cfg and created a new one:
 
    sudo mv /opt/zeek/etc/node.cfg /opt/zeek/etc/node.orig
    sudo nano /opt/zeek/etc/node.cfg
 
Contents:
 
    [logger]
    type=logger
    host=zeek-michael
 
    [manager]
    type=manager
    host=zeek-michael
 
    [proxy-1]
    type=proxy
    host=zeek-michael
 
    [worker-1]
    type=worker
    host=zeek-michael
    interface=ens18
 
    [worker-2]
    type=worker
    host=zeek-michael
    interface=ens19
 
### networks.cfg
 
    sudo nano /opt/zeek/etc/networks.cfg
 
Contents:
 
    #SEC350 NETWORKS
    172.16.50.0/29 SEC350-DMZ
    172.16.200.0/28 SEC350-MGMT
 
### JSON Logging
 
Appended to /opt/zeek/share/zeek/site/local.zeek:
 
    @load policy/tuning/json-logs.zeek
 
### Log Rotation
 
In /opt/zeek/etc/zeekctl.cfg:
 
    LogRotationInterval = 86400
 
### root PATH
 
    echo 'export PATH=$PATH:/opt/zeek/bin' >> /root/.profile
    source /root/.profile
 
---
 
## Deploying Zeek
 
    sudo su
    source /root/.profile
    zeekctl
 
Inside zeekctl:
 
    deploy
    status
 
All five nodes (logger, manager, proxy-1, worker-1, worker-2) confirmed running.
 
---
 
## Traffic Capture and Analysis
 
### DNS and HTTP (Deliverables 3 and 4)
 
Captured traffic on edge01's LAN interface:
 
    timeout 60 tcpdump -i eth1 -w /tmp/dns_capture.pcap
 
From wks1, performed nslookup queries and browsed to nginx over HTTP while the capture ran. Transferred the pcap to zeek and processed it:
 
    scp /tmp/dns_capture.pcap michael@172.16.50.6:/home/michael/dns_capture.pcap
    mkdir ~/dns_test && cd ~/dns_test
    /opt/zeek/bin/zeek -C -r /home/michael/dns_capture.pcap policy/tuning/json-logs.zeek
    cat dns.log | grep 172.16.150.100
 
DNS queries from wks1 (172.16.150.100) to mgmt02 (172.16.200.11) were visible in dns.log. HTTP traffic to nginx (172.16.50.3) was visible in http.log.
 
### Traveler Traffic (Deliverables 5 and 6)
 
Captured traffic on edge01's WAN interface:
 
    timeout 60 tcpdump -i eth0 -w /tmp/traveler_capture.pcap
 
From traveler, browsed to nginx over HTTP and SSH'd to jump. Transferred and processed the pcap on zeek:
 
    scp /tmp/traveler_capture.pcap michael@172.16.50.6:/home/michael/traveler_capture.pcap
    mkdir ~/traveler && cd ~/traveler
    /opt/zeek/bin/zeek -C -r /home/michael/traveler_capture.pcap policy/tuning/json-logs.zeek
 
HTTP traffic appeared in http.log and SSH connection details appeared in ssh.log including cipher and key exchange information.
 
### RDP Traffic (Deliverable 7)
 
Since RDP traffic between wks1 and mgmt02 passes through fw-mgmt rather than edge01, the capture was taken on fw-mgmt instead:
 
    sudo tcpdump -i eth1 -w /tmp/rdp_capture.pcap port 3389
 
The pcap was transferred via edge01 as a middle hop to reach zeek:
 
    scp /tmp/rdp_capture.pcap michael@172.16.150.2:/tmp/rdp_capture.pcap
    scp /tmp/rdp_capture.pcap michael@172.16.200.13:/home/michael/rdp_capture2.pcap
 
Processed on zeek:
 
    mkdir ~/rdp_test && cd ~/rdp_test
    /opt/zeek/bin/zeek -C -r /home/michael/rdp_capture2.pcap policy/tuning/json-logs.zeek
    cat rdp.log
 
RDP session details were visible in rdp.log.
 
---
 
## Issues Encountered
 
- Repository URL typo during Zeek install — xUbuntu_ss.04 instead of xUbuntu_22.04. Fixed by removing the bad sources file and re-adding the correct one.
- zeekctl command not found after sudo su because /root/.profile was not sourced in the new session. Fixed by running source /root/.profile before zeekctl.
- http.log not generated initially because the DNS capture used a port 53 filter excluding HTTP traffic. Fixed by running a new unfiltered capture.
- Chrome browser caching caused 304 Not Modified responses. Fixed by using curl for a guaranteed fresh HTTP GET.