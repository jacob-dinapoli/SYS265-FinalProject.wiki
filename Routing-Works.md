[OpnSense](https://opnsense.org) is an Open Source Firewall and routing software, which is easy to use and build on all platforms. This software includes most of the features available in expensive and commercial firewalls, which brings a rich feature set of commercial offerings with the benefit of open and verifiable sources. Some features include forward caching proxy's, traffic shaping, and intrusion detection and easy OpenVPN setup. In the configuration below we will provide routing services between a Local Area Network and Wide Area Network within the VSphere environment. 

* First Step: Edit Settings on FW01
  * Make sure the Network Adapter 1 is set to the WAN. 
  * Make sure the Network Adapter 2 is set to the LAN. 
* Second Step: Assign Interfaces
  * When you have the "enter an option" select 1 to reassign interfaces
  * Do not configure the VLANs for now 
  * The WAN interface name should be changed to em0
  * The LAN interface name should be changed to em1
  * When prompted for an optional interface just select <ENTER>
* Third Step: Set Interface IP address
  * Select 2 to Set Interface IP address 
  * Select 2 again to pick the WAN interface
  * Do not use DHCP to configure the WAN IPv4 address
  * Enter the address of 10.0.17.23, where X is your assigned /24 octet. 
  * We are using a 24 bit subnet mask. 
  * for the WAN, the upstream gateway is 10.0.17.23.
  * Use the gateway as your IPv4 name server as well, so put yes. 
  * Put no for configuring the WAN interface via DHCP6. 
  * Press <ENTER> to bypass the IPv6 configuration. 
  * Respond NO to revert to HTTP as the web GUI protocol. 
  * This will use a secure https. 
* Fourth Step: Configure LANs Interface
  * Select 2 to set Interface Ip address. 
  * Select 1 to pick the LAN interface. 
  * Do not use DHCP to configure the WAN IPv4 address. 
  * Enter the new LAN Ipv4 address: this will be 172.16.1.2 
  * We are using a 24 bit subnet mask. 
  * There is no upstream LAN gateway, so press <ENTER>. 
  * Put no for configuring the LAN interface via DHCP6. 
  * Press <ENTER> to bypass the IPv6 configuration. 
  * Put no for the DHCP server on LAN. 
  * Respond NO to revert to HTTP as the web GUI protocol. 
* Routing is set for FW01 

# Routing for all other systems
* Make sure the device is connected to the LAN interface via the external VM settings.
* When configuring the network settings:
  * Set the gateway to 172.16.1.2
  * Post ADDS installation:
    * Set the preferred DNS servers to 172.16.1.7 and 172.16.1.6
  * Post establishing the domain
    * Make sure the device is joined to the domain
* Each system should be able to talk to one another