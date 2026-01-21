Michael Sargent
SEC-350-02, [Date]

-----
#  LAB-00 ,Tech Journal
-----
`Overview:`
Network setup of basic environment. 

Firstly I configured adapters through ProxMox to have the relevant interfaces on the FW, This required adding two more network adapters to the box, the interfaces added were the WAN, LAN, and DMZ to the firewall.
## Trouble Shooting:


## Network Diagram:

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
