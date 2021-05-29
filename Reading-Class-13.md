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
* 
