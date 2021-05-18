# What is a Site-to-Site VPN?
* A connection between multiple networks. Can be anything from a large corporate network with multiple offices working with each other or a single branch office network with a central office and many branch locations
* Good for companies that need to prioritize private, protected traffic and especially helpful for organizations with more than one office spread out over a large region. 
* Site-to-site VPN example: access resources stored on a primary network, e.g. servers handling email or storing data. The server can be the ops hub for a company's application and a VPN gives all sites full access to the application, just as if it were located inside the office.

## Consumer Market Benefits
* Useful for people wanting to mask their IP addresses and surf the internet anonymously. Hidden IP lets people download torrents without giving away their identity.
* Also access geo-blocked content no matter where you live.
* Enhanced security via an encrypted VPN connection

## Types of VPNs
* Remote VPN: temporary connection set up between two or more users and a central location. The remote access VPN gives each location access to a data center. 
     * Useful tool for companies with remote workers who need to access sensitive information stored in company servers. They could just connect to a remote access VPN and access the resources they need to do their jobs. 
* Intranet-Based VPN: Connects more than one local-area network (LAN) to form a WAN. Companies can also use this configuration to incorporate software-defined WAN (SD-WAN). 
     * Useful tool for combining resources stored across multiple physical offices securely, as if they were all in the same physical location. 
     * Example use case: each office has design schematics that are constantly being updated and adjusted for clients, an intranet-based site-to-site VPN gives decision-makers in a number of offices secure access to everything produced without worrying about their physical location. 
* Extranet-based Site-to-Site: Used by two or more different companies that want to share some resources, but keep other resources private. With this configuration, each company could connect to the VPN and select they they want to make available to other companies. This let's everyone share without having to risk exposing proprietary information. 

## Site-to-Site VPN
* Uses the existing network for an organization plus the public internet. To set this up you need a VPN gateway to secure the data traveling back and forth. 
* You make a tunnel that connects two networks, which requires three components: a base network in one location, a satellite network in another location, a tunnel with security gateways on each end.
* This tunnel burrow through or sits on top of a physical internet connection. BUT, the tunnel is secure so people using the physical network can't access it. For this to happen though, each site using the VPN needs a gateway. These gateways encrypt the data as it enters the tunnel, and when the data arrives at its destination it meets the other gateway to decrypt the data. 
* Gateways might use a network access server and a secure access service edge (SASE), which forces users to have to provide credentials before they can gain access to the VPN. Note: a firewall can also be used to restrict the type of traffic allowed. 

## MPLS Site-to-Site VPN
* MPLS is good for organizations wanting to send data between two locations. An MPLS site-to-site VPN depends on infrastructure made available by the VPN provider, as opposed to the company that uses the VPN. 
* The configuration of an MPLS VPN involves creating VPN connections between the primary site and the satellite sites.
* Works through labels that route data packets to their destination instead of using IP addresses. Nodes interpret the labels and send the data packets directly to the next destination.

## Considerations
* It's good to think about some of the considerations for using a VPN connection: the number of locations, business size, distance between locations, resources locations need to share with each other.
* A site-to-site VPN is a good idea if a business has several locations, each with employees that need to share resources provided by the main office. Businesses using this type of setup can help make sure all employees have secure access to the same resources.
* There are some key components of a site-to-site VPN:
     * Security
     * Easy to utilize (access from a web browser, for example)
     * Simple, secure, scalable
     * Continuity 
     * Flexible deployment 

## Resources
* https://www.fortinet.com/fr/resources/cyberglossary/what-is-site-to-site-vpn

 