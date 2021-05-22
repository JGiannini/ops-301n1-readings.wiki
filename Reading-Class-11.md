# Network Address Translation (NAT)
* To access the internet we need one public IP address and we can use a private IP address as part of a private network. 
* NAT basically lets us have a lot of devices on our private network access the internet through a single public address. 
* NAT also handles translating port numbers.
* NAT usually does its magic on a router or firewall.

## Network Address Translation (NAT) Working 
* Packet traverse outside the local network -> NAT converts that local IP address to a global public IP address. When the packet enters the local network -> global public IP address gets converted to a local private IP address. 
* If NAT runs out of addresses in the pool then packets get dropped and then it would send a ICMP host unreachable packet to the destination.
* We mask ports to avoid conflict with NAT translation replies. NAT masks the source port number and creates an entry in the NAT table. 

## Inside and Outside Addresses
* Inside address = addresses to be translated 
* Outside address = addresses are outside the organization's control, i.e. the network addresses in which address translation will be done. 

## Network Address Translation Types
* Static NAT: A single unregistered, aka "private" IP address gets mapped to a legally registered Public IP address, via one-to-one mapping between local and global addresses. Usually we use this for web hosting and not usually used so much in organizations. Why? Well if there are 1000 devices needing access to the internet, the organization has to buy 1000 public addresses.
* Dynamic NAT: Private IP address gets translated into a Public IP address from a pool of public IP addresses. If the IP address of the pool is not available, then the packet gets dropped.
* Port Address Translation (PAT): Known as NAT overload, it's when many local (private) IP addresses are translated into a single registered IP address.

## NAT Pros and Cons
* Pros: Conserves registered IP addresses (aka public IP addresses), provides privacy since the device IP address sending and receiving traffic gets hidden, eliminates address renumbering when a network changes
* Cons: Translation can cause delays, some applications won't work with NAT enabled, complicates tunnel protocols (IPsec), and given a router itself is a network layer device it should not mess with port numbers (the next layer up the OSI stack, transport layer), but it has to because of NAT. 

Source: https://www.geeksforgeeks.org/network-address-translation-nat/
