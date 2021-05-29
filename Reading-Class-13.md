# How to capture network traffic? SPAN vs TAP
## Port Mirroring
* Port Mirroring, a.k.a. SPAN, is a traffic monitoring method that forwards a copy of every incoming and outgoing packet from one or many ports or VLANs of a switch to another port that has an analysis device connected. 
* We manage port mirroring locally or remotely.
* In order to get this set up, an admin chooses one or many ports where the packets are copied (source ports) and another port or ports where the copies of the packets get sent (destination port). 
* We can include all packets in the port mirror or just the ones that get transmitted/received. 
* Port Mirroring is the most commonly used method for capturing traffic because it's cheap, flexible with how much traffic can be captured at one time, and remotely configurable. 

## Port Mirroring Drawbacks
* Consumes significant amount of CPU resources
* Risk of not receiving some packets
* If there is any traffic congestion at the switch level, port mirroring can drop some traffic
* Passive TAP might be a better long-term monitoring solution

## Port Mirroring Advantages
* Cheap (relatively)
* Remote configuration is possible
* It's the only method that can capture intra-switch traffic
* Also a good way to capture traffic on many ports at once

## How to Capture: Network TAP
* Network Terminal Access Point (TAP) is the device we use to passively capture traffic on a network.
* We can use this to monitor the traffic between two points in a network. 
* A network TAP has three ports: A port, B port, and a monitor port.
     * To place a tap between points A and B, the network cable between point A and point B gets replaced with a pair of cables, one that goes to the TAP's A port and the other one going to the TAP B's port. The job of the TAP is to pass all traffic between the two network points. TAP can also copy the traffic to its monitor port. 
* Network TAPs are commonly used by monitoring and collection devices like APS. 
* TAPs is also used in security applications 

## TAPs Advantages:
* No risk of dropped packets
* Monitors all packets
* Gives us full visibility

## TAPs Disadvantages:
* Devices sometimes requires two listening interfaces 
* Expensive
* No visibility on intra-switch traffic
* Not appropriate for monitoring narrow traffic range

### Resource:
* https://accedian.com/blog/capture-network-traffic-span-vs-tap/
