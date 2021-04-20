# What is a Windows Domain and How Does It Affect My PC?
## What is a domain?
* A domain lets admins manage a large number of PCs from a single system.
* A domain controller is a server that has "control" over the domain and all the computers on it.
* Usually domains consist of PCs on the same local network, but a computer joined to a domain can communicate with its domain controller over VPN. So this is what lets businesses and schools remotely manage laptops provided to employees or students.

## What Happens When Joined to a Domain?
* When a computer joins a domain it stops using its own local user accounts.
* Instead, user accounts and passwords are managed via the domain controller.
* When you use a PC on a domain, the PC has to authenticate your username and password with the domain controller to check if you are legit.
* This means you can log in with the same username and password on any computer that is joined to the domain!

## Group Policy Settings 
* Admins have the ability to change group policy settings on the domain controller.
* Every PC on the domain will then inherit these settings from the domain controller and again, override any local settings specified by a user.
* So, all settings are controlled from a single place and this lets admins "lock" PCs if needed. 
* If a PC is joined to a domain, you likely can't change any system settings
* Note: because domains are not intended for home users, only Windows Professional or Windows Enterprise PCs can be joined to a domain. Windows RT also can't join a domain.
* Group Policy Objects can be used to remotely install software on any PC joined to a domain, or set accessibility controls for software, or even control whether files can be downloaded from the Internet. 

## Part of a Domain?
* To check if your PC is part of a domain, do the following: Control Panel > click System and Security category > click System > Look under Computer Name, Domain, and Workgroup settings" > If there is "Domain": followed by the name of a domain, then it is joined to a domain. If there is "Workgroup": followed by the name of a workgroup, then the PC is joined to a workgroup instead of a domain.

## Difference Between WorkGroups and Domains
* Every PC that is not joined to a Domain is part of a Workgroup. 
* A Workgroup is a group of PCs on the same local network. No PC on a Workgroup can control any other PC, they are like equals.
* Workgroups do not require any passwords.
* Workgroups have been replaced by Homegroups, so that is what you would need to configure in order to share files and printers at home. [Here is a link to set that up](https://www.howtogeek.com/school/windows-network-sharing/lesson5/all/).

## Joining and Leaving Domains
* Can't just leave a domain without admin doing so via the domain controller
* Old PC joined to a domain you can't control? Gain access by reinstalling windows. This works because domain settings are tied to your OS, so reinstalling gives you a fresh system. 

## Limits
* Domains can be used to limit what someone can do on a PC.
* Remember, the Domain Controller is used to control what PCs on a domain can or can not do.  

Source: https://www.howtogeek.com/194069/what-is-a-windows-domain-and-how-does-it-affect-my-pc/

# Top 10 Dangerous DNS Attacks and Prevention Measures
## UDP
* DNS mostly uses UDP, and sometimes TCP. UDP is connectionless, making it easier to fool.
* This makes it popular as a DDoS attack
* According to [IDC research](https://www.efficientip.com/resources/idc-dns-threat-report-2019/), in the United States the average price of a DNS attack is more than $1 million.

## Common DNS Attacks
1. DNS Cache Poisoning Attack
2. Distributed Reflection Denial of Service (DRDoS)
3. DNS Hijacking
4. Phantom Domain Attack
5. TCP SYN Floods
6. Random Subdomain Attack
7. DNS Tunneling
8. DNS Flood Attack
9. Domain Hijacking
10. Botnet-based Attacks

Reference: https://cybersecuritynews.com/dns-attacks/
