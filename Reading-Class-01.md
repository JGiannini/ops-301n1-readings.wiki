# What’s the Difference Between Windows and Windows Server?
## Similar But Not the Same
* Both have a similar looking desktop, same task view button, same kernel, and can even run the same software.
* So what's the difference? Microsoft designed Windows 10 as something you sit down in front of to use whereas Windows Server is used as a server that runs services people access via a network. 
* Windows Server has a desktop view, but it's actually recommended to just install it without the GUI to reduce overhead (every bit of space and processing counts for a server)
* If trying to keep things slim, it;s recommended to use Nano Server, which has no GUI or local login capabilities and so it uses a lot less space vs. a standard server install. 

## Software Included
* Right after Windows Server loads up, you'll see a Server Manager program launch. 
* We can use this Server Manager for Windows Deployment Services, DHCP services, and Active Directory Domain Services. What can we do with these? We can deploy an OS remotely to other machines, create static IP addresses, control network domains for joining other PCs to a domain, and create domain users.
* Windows Server also supports SMB Direct for rapid file sharing, and better support for RFS.
* Servers work together to accomplish tasks, so one server might take care of one role mentioned above, and another might take on other roles. This makes things more efficient and provides redundancy. 

## Locked and Loaded
* Windows Server supports powerful hardware with an upper limit of 24 TB of RAM...crazy!
* Servers need high amounts of RAM to help manage a lot of users, PCs, and even provide VM services via Hyper-V
* Windows Server also supports up to 64 sockets and has no limit on the number of cores.
* Windows Server is stripped down in terms of programs installed...there's no Cortana, Microsoft Store, Edge, or Timeline. It still uses Internet Explorer and it is locked down to prevent normal browsing. 
* Windows Server also does not allow you to sign in with a Microsoft Account, so you can't bring any settings from another PC. You need to sign in with a local account or a domain account. 
* You can also disable updates entirely through Group Policy for Windows Server
* Windows Server licenses aren’t easy to buy either and they cost $$$

## Bottom Line
* Personal home use should always be Windows 10.
* Need to manage other PCs or provide a File Server or a web server, choose Windows Server.

