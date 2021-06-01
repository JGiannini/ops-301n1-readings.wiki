# Network scanning with NMAP
## Ports and Port Scanning
* A port is a virtual location where networking communication starts and stops. 
* There are two types of network ports: TCP and UDP
* 65,536 ports available. First 1023 TCP ports are well-known and reserved for things like HTTP, SSH, etc. 1024-49151 are available for services or apps to use but have to be registered with IANA. Ports 49152 and higher are free to use without registration. 
* A port scanner is a program we can use to check network ports for one of three possible states: open, closed, or filtered. 
* Port scanners help us diagnose network and connectivity issues, but attackers can also use them to detect access points and figure out the types of devices running on the network like firewalls, proxy servers, or VPN servers. 
* Nmap is one of the most popular open-source port scanning tools available. Other tools include Solarwinds Port Scanner, Netcat, Advanced Port Scanner, and NetScan Tools.

## Operation
* Port scanner sends network request (packet of network data) to connect to a specific TCP/UDP port on a computer and captures the response. 
* Port scanners send a TCP or UDP network packet to a port and ask about the port's current status. The three responses are:
     * Open, Accepted: Computer responds back to us and asks if there is anything it can do for us.
     * Closed, Not Listening: Computer replies back that the port is in use and not available right now. 
     * Filtered, Dropped, Blocked: The computer does not respond.

## Techniques
* Ping Scan: Looks for any ICMP replies showing a target port is alive
* TCP Half Open: Fast, common scan that requests an ACK packet, a.k.a. SYN scan
* TCP Connect: Like the TCP Half Open Scan but this one completed the TCP connection
* UDP: Slower than TCP and works best when used to send a specific payload to a target, like a DNS request
* Stealth Scan: Ninja quiet, used by hackers and does not usually show up in logs
* TCP ACK Scan: Maps firewall rulesets
* TCP Window Scan: Differentiates open ports from closed ports but doesn't work on every system
* -scanflags: Advanced users can send custom TCP flags in a scan via Nmap. 

## Detection
* Port scans help us proactively detect and close possible vulnerabilities attackers can exploit. 
* Several methods available, popular dedicated scanning options include PortSentry and Scanlogd. Netcat also includes scanning features and the ability to create a chat server or program specific packets for testing. 
* Intrusion Detection Systems (IDS) can also be used to detect port scans. 
* Be careful: running port scans without permission is considered an aggressive act and if on a shared network, scanning a system that is not under your control is not good. 

### Resource
* https://www.varonis.com/blog/port-scanning-techniques/




