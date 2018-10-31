#### Want stuff to hack? Here's what we're serving from the closet.
[How to Connect](https://github.com/DATDA/main/wiki/Getting-the-right-connections)

### Hack These (Sandbox Network):

| IP | Level | System | Notes |
| -- | -- | -- | -- |
| 10.11.11.4 | Easy | [metasploitable](https://metasploit.help.rapid7.com/docs/metasploitable-2-exploitability-guide) | msfadmin password changed |
| 10.11.11.5 | Easy | [OWASP Bricks](https://sechow.com/bricks/) | Currently broken |
| 10.11.11.55 | Easy | [DVWA](http://www.dvwa.co.uk/) | admin:password |
| 10.11.11.30 | Easy | [B2R - Lampiao](https://www.vulnhub.com/entry/lampiao-1,249/) | |
| 10.11.11.31 | Easy | [B2R - Toppo:1](https://www.vulnhub.com/entry/toppo-1,245/) | |
| 10.11.11.?? | Easy | [B2R - Android4:1](https://www.vulnhub.com/entry/android4-1,233/) | Currently broken |
| 10.11.11.?? | Easy | [B2R - Temple of Doom:1](https://www.vulnhub.com/entry/temple-of-doom-1,243/) | Currently broken |
| 10.11.11.33 | Easy | [B2R - Lin.Security:1](https://www.vulnhub.com/entry/linsecurity-1,244/) | |
| 10.11.11.40 | Easy | [B2R - MinU:1](https://www.vulnhub.com/entry/minu-1,235/) | |
| 10.11.11.39 | Easy | [B2R - JIS-CTF:VulnUpload](https://www.vulnhub.com/entry/jis-ctf-vulnupload,228/) | |
| 10.11.11.?? | Easy | [B2R - Blacklight:1](https://www.vulnhub.com/entry/blacklight-1,242/) | Currently broken |
| 10.11.11.41 | Easy | [B2R - Bob:1.0.1](https://www.vulnhub.com/entry/bob-101,226/) | |
| 10.11.11.?? | Easy | [B2R - Pinky's Palace:v1](https://www.vulnhub.com/entry/pinkys-palace-v1,225/) | Currently broken |
| 10.11.11.42 | Easy | [B2R - BlackMarket:1](https://www.vulnhub.com/entry/blackmarket-1,223/) | |
| 10.11.11.49 | Easy | [B2R - XVWA:1](https://www.vulnhub.com/entry/xtreme-vulnerable-web-application-xvwa-1,209/) | |
| 10.11.11.48 | Easy | [B2R - LazySysAdmin:1](https://www.vulnhub.com/entry/lazysysadmin-1,205/) | |
| 10.11.11.50 | Easy | [B2R - Cyberry:1](https://www.vulnhub.com/entry/cyberry-1,217/) | |
| 10.11.11.?? | Easy | [B2R - USV:2017](https://www.vulnhub.com/entry/usv-2017,219/) | Currently broken |
| 10.11.11.51 | Easy | [B2R - Bulldog:1](https://www.vulnhub.com/entry/bulldog-1,211/) | |
| 10.11.11.?? | Easy | [B2R - RickdiculouslyEasy:1](https://www.vulnhub.com/entry/rickdiculouslyeasy-1,207/) | Currently broken |
| 10.11.11.?? | Medium | [B2R - Node:1](https://www.vulnhub.com/entry/node-1,252/) | Currently broken |
| 10.11.11.34 | Medium | [B2R - wakanda:1](https://www.vulnhub.com/entry/wakanda-1,251/) | |
| 10.11.11.35 | Medium | [B2R - Rotating Fortress:1.0.1](https://www.vulnhub.com/entry/rotating-fortress-101,248/) | |
| 10.11.11.?? | Medium | [B2R - Bulldog:2](https://www.vulnhub.com/entry/bulldog-2,246/) | Currently broken |
| 10.11.11.37 | Medium | [B2R - ch4inrulz:1.0.1](https://www.vulnhub.com/entry/ch4inrulz-101,247/) | |
| 10.11.11.36 | Medium | [B2R - Basic Pentesting:2](https://www.vulnhub.com/entry/basic-pentesting-2,241/) | |
| 10.11.11.38 | Medium | [B2R - GoldenEye:1](https://www.vulnhub.com/entry/goldeneye-1,240/) | |

### Hack These, If You Can (Blue Team Network):
Note: All are in a private subnet accessible through 10.11.11.3 to simulate a public/private corporate network connected to the internet. 

| Private IP | Public Port | System | HIDS/AV | Notes |
| -- | -- | -- | -- | -- |
| 192.168.1.1 | - | [pfSense](https://www.pfsense.org/) | - | In-line firewall for the entire network |
| 192.168.1.2 | 22 | [SecurityOnion](https://securityonion.net/) | [OSSEC](https://www.ossec.net/) | [SIEM](https://en.wikipedia.org/wiki/Security_information_and_event_management) for the network. Has a network tap in-front of the firewall. |
| 192.168.1.3 | - | DC01 | [OSSEC](https://www.ossec.net/)/MSDefender | Windows Server 2016 acting as the [Domain Controller](https://en.wikipedia.org/wiki/Domain_controller) (DATDA.local)|
| 192.168.1.4 | 80 | Ubuntu 16 | [OSSEC](https://www.ossec.net/) | Apache webserver for static pages |
| 192.168.1.5 | 8080 | Ubuntu 18 | - | Nginx webserver + php7.2 serving [picoCMS](http://picocms.org/) |
| 192.168.1.6 | - | Windows 10 | MSDefender | Workstation, joined to the DATDA domain |
| 192.168.1.7 | - | CentOS 7 | - | - |
| 192.168.1.8 | - | Windows 7 | MSDefender? | Workstation |
| 192.168.1.9 | - | Windows 8.2 | MSDefender? | Workstation |

### Don't Hack These:

| IP | System | Notes |
| -- | -- | -- |
| 10.11.11.6 | management | For managing the physical hosts |
| 10.11.11.7 | wonderland | [Jump Box](https://en.wikipedia.org/wiki/Jump_server) for connecting to the Sandbox network (10.11.11.0/24) |