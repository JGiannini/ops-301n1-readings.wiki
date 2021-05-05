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


# What Is Wireshark and How Is It Used?


Resources:
* https://www.comptia.org/blog/layers-2-and-3-osi-model
* https://www.comptia.org/content/articles/what-is-wireshark-and-how-to-use-it