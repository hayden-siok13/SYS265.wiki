# Overview
The first lab has us setting up our vcenter environments. This set up will function as the basis/starting point for all other labs that we do.

# Cabling Machines/Systems
The first step we will be taking to set up our environment is to properly cable everything. To start off all of the machines/systems network adapters will be set to the class WAN. We do not want this as it will allow anyone on the WAN to be able to connect to and access our machines. The only thing we want connected to the WAN is the firewall. All other systems in the environment will be on our personal LAN that connects to the firewall. This will cause all traffic from outside of the LAN (so all internet/web traffic) to go through the firewall then to our systems. 
### How to Cable The Machines
In vcenter under Summary is the VM Hardware, there click Edit. In the window pop up find Network Adapter 1. Use the network drop down to pick the desired Network. 