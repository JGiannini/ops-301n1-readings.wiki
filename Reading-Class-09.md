# CIDR Block Notation Explained in 2 Minutes
## What is CIDR Block Notation
* A way of representing a CIDR block, a.k.a. a range of IP addresses. 
* When we make a network, we want to make sure we have enough IP addresses available to us without making the CIDR block too large and wasteful

## Octets
* An IPv4 address is represented as four, 8-bit decimal numbers known as octets that are separated by dots. Example: 127.0.0.1 (localhost)
* An 8-bit number has a range of 0-255
* All four octets together add up to 32 bits for a total range of 0.0.0.0-255.255.255.255.
* We would represent this in CIDR as 0.0.0.0/0, where the digit after the "/" tells us how many bits make up the mask.
* Example: 10.0.0.0/16 means half of the available bits for the mask are being used. Masking is left-aligned thus we have the range 10.0.0.0-10.0.255.255. The first two octets are masked and don't change, so we have a range of 65,536 (2>16th) IP addresses.
     * Want a smaller range? We could write 10.0.0.0/17 which gives us a range of 32,768 or 2>15th IP addresses
* Remember: the larger the mask, the smaller the range. 
     * 10.0.0.0/24 gives us a range of 10.0.0.0-10.0.0.255, which is 256, 2>8th IP addresses.

# What is Network Segmentation and Why It Matters?
## Network Segmentation
* Different parts of a computer network are separated by devices like bridges, switches, and routers. Network segmentation is both a discipline and a framework.
* Benefits include: Limiting access privileges to those who need it, Protecting a network from cyberattack, boosting network performance by reducing the number of users in specific zones.

## Why is it Important?
* Our static IP addresses need backup beyond what a firewall can provide. Firewalls can be outdated and they don't do everything we need to protect digital assets. We need extra protection in case a threat actor gets past the firewall. 
* Systems and services need to be isolated from one another to prevent a small breach from becoming a huge one.
* Smart lighting system vs. customer database...both are virtualized but have significant differences in risk and liability. 

## Types of Network Segmentation
Different types of network zones we should consider establishing:
* Users - Access control lists, who needs the least amount of privilege on a network. These levels should be based on the user's role and needs. How many admins have full rights?
* Screened Subnet - Subnetworks that expose externally facing systems, basically where all the handshakes take place.
* Guest Network - Separate Guest Wi-Fi from the corporate Wi-Fi. Even home routers are capable of doing this. 
* IT Workstations - Dev network for IT segmented out for testing. No one outside IT should have access.
* Servers by Department - Limit malware crawl by creating a public drive and a private drive and then segmenting access on the private drives to users within specific teams or departments.
* VOIP/Communications - Boost performance and reduce security risk by placing communications systems on their own network zone. 
* Traditional Physical Security - Camera, ID scanners, etc. need to be on their own network zone. Sometimes physical breaches can be more harmful than digital ones. 
* Industrial Control Systems - HVAC for example, like the Target non-segmented network compromise, needs two-factor auth and should be segmented.
* Customer Database - Consider compliance requirements, needs to be more secured than anything else. HIPAA, HiTRUST, FINRA, GDPR, PCI-DSS, etc.
* Make sure you configure intrusion detection systems on both internally segmented network zones AND public-facing networks.

Resources:
* https://medium.com/@acropoiesis/cidr-block-notation-explained-in-2-minutes-1010ec0dbc15
* https://www.comptia.org/blog/security-awareness-training-network-segmentation

