image::url[alt]Michael Sargent
SEC-350-02, [Date]

-----
#  LAB-01 ,Tech Journal
-----
`Overview:`

Lab 01 established the foundational network infrastructure by connecting three network segments (WAN, DMZ, and LAN) through a VyOS firewall/router and deploying initial services in the DMZ.

## Trouble Shooting:
Had the issue that my rw01 box could not ssh to the web01 box, could nto find the issues. 
looked at firewall misconfiguration and ssh ports not configured as well as root login permissions.
in the end a redeployment/redo of the lab solved the issue, I am suspecting a error with the VM and not with my set up.


## Network Diagram:
<img width="595" height="447" alt="image" src="https://github.com/user-attachments/assets/47c2bb13-0504-4463-a458-5627908d8e80" />

### More Knowledge Required:

- Allow Ports 514 TCP/UDP through:
  - Allow TCP port 514 permanently
``` sudo firewall-cmd --zone=public --add-port=514/tcp --permanent ```
  - Allow UDP port 514 permanently
``` sudo firewall-cmd --zone=public --add-port=514/udp --permanent ```
  - Reload the firewall to make the changes active
``` sudo firewall-cmd --reload ```
  - Verify the rules are applied
``` sudo firewall-cmd --list-all ```

- Add http and https to web server firewall:
  - ``` sudo firewall-cmd --permanent --add-service=http ```
  - ``` sudo firewall-cmd --permanent --add-service=https ```
  - ``` sudo firewall-cmd --reload ```
