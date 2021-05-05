# Understanding Network Data Delivery: Layers 2 and 3 of the OSI Model
## OSI Model
* Series of layers computer systems use to communicate
* 7 layers in total, and the networking layer is layer 3
* Network layer is responsible for packet forwarding, which includes routing.
* Layer 2 is the data link layer, and it is where data is transferred between nodes on a network segment across the physical layer (Layer 1). 
* We divide Layer 2 into 2 parts: MAC and data link sublayers. These have to do with addressing and the layout of data frames.

## Seven Deadly Layers
* Physical - Cables used to actually transmit data
* Data Link - Consists of the Media Address Control (MAC) sublayer, like a serial number attached to a mobile home for example. Computers all have a similar addressing scheme, with an address etched into the physical network interface card that is unique and identifies the device. Also contains the Data Link sublayer, which is how data frames are structured and placed on the network for data to be able to transmit. A Frame contains the MAC address of the source of the frame and the MAC address of the intended recipient.  
* Network - This layer provides the structure for how data is best transferred from one network to another. Just like the postal service delivers packages to addresses, we need to use routers. At this layer we create an outside "envelope" over the layer 2 frame that also includes the layer 3 address of the sender of the packet PLUS the layer 3 address of the recipient. 
     * We can divide Layer 3 addresses in a way that we can identify a specific network address and a specific host / group of hosts. 
     * When the recipient's network address is different from the sender's network address, packets get directed to the network's router for delivery!
* Transport - We use the TCP/IP protocols for communication across networks. 
* Session
* Presentation
* Application

* Big takeaway: A portion of an IP address gets allocated for both network and host identification. Devices on the same network can communicate effectively at Layer 2, while devices on different networks communicate by directing output data to routers that are in charge of delivery to the other network.

# What Is Wireshark and How Is It Used?
## Wireshark
* Wireshark is a network protocol analyzer. It captures packets from a network connection.
* A packet is a discrete unit of data in a typical Ethernet network
* Programs like this are called packet sniffers

## 3 Tasks to Rule Them All
Wireshark does three essentials things:
* Packet Capture - listen to network connection in real-time and grab the traffic stream, which could be 10s of thousands of packets at a time.
* Filtering - Slices and dices all of the random live data using filters. Applying a filter helps us get the info we need to see
* Visualization - Lets us dive right into the middle of a network packet and visualize the entire conversation and network stream.

Packet sniffing is kinda like cave spelunking. We are using a "flashlight" to see what cool stuff we can find. Wireshark lets us hunt around tunnels and tubes to see what we can see! 

## What it is used for
* Helps us troubleshoot networks that might be encountering performance issues. 
* We can use Wireshark to trace connections, view contents of suspicious network transactions and identify bursts of network traffic. 

## When we use it
* Government agencies, educational institutions, corporations, small businesses and nonprofits alike to troubleshoot network issues, or we can use it as a learning tool ourselves to help understand network traffic analysis and how communication takes place when certain protocols are used and where things can go wrong when issues occur.
* Important to keep it mind that it can't help us if we don't understand network protocols. We need to understand three-way handshakes and protocols like TCP, UDP, DHCP, and ICMP. It also can't grab traffic from all of the other systems on the network or apply actual alerts because it is NOT an intrusion detection system (IDS)  


Resources:
* https://www.comptia.org/blog/layers-2-and-3-osi-model
* https://www.comptia.org/content/articles/what-is-wireshark-and-how-to-use-it