# Overview
The first lab has us setting up our vcenter environments. This set up will function as the basis/starting point for all other labs that we do.

# Cabling Machines/Systems
The first step we will be taking to set up our environment is to properly cable everything. To start off all of the machines/systems network adapters will be set to the class WAN. We do not want this as it will allow anyone on the WAN to be able to connect to and access our machines. The only thing we want connected to the WAN is the firewall. All other systems in the environment will be on our personal LAN that connects to the firewall. This will cause all traffic from outside of the LAN (so all internet/web traffic) to go through the firewall then to our systems. 
### How to Cable The Machines
In vcenter under Summary is the VM Hardware, there click Edit. In the window pop up find Network Adapter 1. Use the network drop down to pick the desired Network. 

# Firewall Setup
Now that all of the systems are properly cabled, the next step is to set up and configure the Firewall. Power on the Firewall if it is not already on and launch the system. Once the Firewall is up it now needs to be configured with proper IP addresses and subnets. The Firewall in this case is a Command Line Interface (CLI). In the CLI choose the option to assign names to the networks. For WAN we will be using em0 and for LAN we are em1. The next step is to assign IP addresses to em0 and em1. Choose the option to assign IP addresses, we will start off with assigning an IPv4 address to em0. Our WAN IP address is given in the class documentation. Give em0 the IP address assigned to you. Double check that the IP address is the one assigned to you. If the wrong IP address is used it can cause issues for the whole class and ruin your setup. We will not be setting up VLANs. For any questions asking about IPv6 answer no. We will not be working with IPv6. When asked for the subnet it is a /24(255.255.255.0) subnet we will be using. Once done with the WAN configure the LAN following the same process. The IP address for the LAN is 10.0.5.2, this is the same for all students. The LAN can be the same for everyone because it does not directly interact with the internet or other students systems. It only interacts within itself and with our WAN. 
### How to Test if Assigned IPs are working
In the Firewall CLI 8 will open a command line. Using this command line try pining google using the 8.8.8.8 and try pinging google using google.com. The commands to do this are 

# Active Directory(AD) Setup
