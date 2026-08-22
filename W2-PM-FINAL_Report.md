M-FINAL Report

## Module W2-PM1: Footprinting Findings
- Target Host: networkwalks.com / scanme.nmap.org
- IP Address: 192.232.216.135
- Tech Stack Identified: Apache Web Server, Bootstrap 7.1, WordPress 7.1, jQuery 3.7.1

## Module W2-PM5: Zenmap Port Scan Results

| Port | Protocol | State | Service | Version |
|---|---|---|---|---|
| 22 | TCP | Open | ssh | OpenSSH 8.9p1 Ubuntu 3ubuntu0.1 |
| 80 | TCP | Open | http | Apache httpd 2.4.52 |
| 9929 | TCP | Open | nping-echo | Nping echo |
| 31337 | TCP | Open | Elite | Elite |

## Security Analysis & Recommendations
- Restrict unneeded services (such as port 31337 and 9929) behind firewall rules.
- Maintain routine patch cycles for OpenSSH and Apache httpd to mitigate potential CVE exploits
