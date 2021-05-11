# VirtualBox Network Settings: Complete Guide

## Adapters
* VirtualBox supports up to eight virtual network adapters, referred to as a Network Interface Controller (NIC)
* Four are configurable via the VirtualBox GUI, and all can be configured with VBoxManage modifyvm command (command line tool useful for configuring all VirtualBox settings).
* Access network adapter settings by Selecting a VM > Settings > Network

## Network Modes
* Not attached: Adapter is installed in the VM, but the network connection is missing, as if we unplugged the Ethernet network cable. Useful for testing. 
* NAT: Network Address Translation. Uses VirtualBox's built in DHCP server and NAT engine and utilizes the physical network adapter of the VirtualBox host as its external network interface. If we configure the network adapters of two or more VMs to use the NAT mode, each VM gets a 10.0.2.15 IP address and is isolated in its own network behind a private virtual NAT device. The default gateway for each VM is 10.0.2.2.
* NAT Network: Similar to NAT mode, however using NAT Network on multiple VMs allows them to all communicate with each other. The network address and name can be changed in the global VirtualBox preferences via File > Preferences. The default address of the NatNetwork is 10.0.2.0/24. The default gateway IP is 10.0.2.1 (the x.x.x.1 template is used to assign the default gateway IP). 
* Bridged Adapter: Connects the virtual network adapter of a VM to a physical network where a VirtualBox host machine's physical adapter is connected. It uses the host network interface for a network connection. This network mode can be used to run servers on VMs we need to be fully accessible from a physical local area network AND this mode lets us access the host machine, hosts of the physical network and external networks. It's like adding another physical host to a network.
    * Promiscuous mode: allows a network adapter to pass all received traffic regardless of the adapter the traffic is addressed.
* Internal Network: Connected to an isolated network. VMs connected to this network can communicate with each other, but they can't communicate with a VirtualBox host machine or with any hosts in a physical or external network. So we could have 3 VMs, set VM1 to also have NAT for a second network adapter and make it the router for the network, then have VM2 and VM3 set only to use Internal Network adapter. This set up allows VM2 and VM3 to access external network if the IP address of the internal network adapter of VM1 is set as the gateway in the network settings of VM2 and VM3. 
* Host-Only: Allows us to setup a VM to communicate with other VMs connected to the host-only network, and with the host machine. The VirtualBox host machine can access all VMs connected to the host-only network. 

## Port Forwarding
* Intercepts the traffic sent to an IP address and port and redirects that traffic to a different IP address and port. 
* Popular use case is for providing access to network services that are hodden behind the NAT from external networks. After configuring port forwarding rules, clients can access the services from outside the network by connecting to the router’s (host’s) external IP address and specified port. 

Resource: https://www.nakivo.com/blog/virtualbox-network-setting-guide/
