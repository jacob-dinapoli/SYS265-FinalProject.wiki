[OpnSense](https://opnsense.org) is an Open Source Firewall and routing software, which is easy to use and build on all platforms. This software includes most of the features available in expensive and commercial firewalls, which brings a rich feature set of commercial offerings with the benefit of open and verifiable sources. Some features include forward caching proxy's, traffic shaping, and intrusion detection and easy OpenVPN setup. In the configuration below we will provide routing services between a Local Area Network and Wide Area Network within the vSphere environment. 

* Edit Settings on FW01
  * Make sure the Network Adapter 1 is set to the WAN
  * Make sure the Network Adapter 2 is set to the LAN
* Assign Interfaces
  * When you are prompted to "enter an option" select `1` to reassign interfaces
    * Do not configure the VLANs for now 
    * The WAN interface name should be changed to `em0`
    * The LAN interface name should be changed to `em1`
    * When prompted for an optional interface just select `<ENTER>`
* Set WAN Interface IP address
  * Select `2` to Set Interface IP address 
    * Select `2` again to pick the WAN interface
    * Do not use DHCP to configure the WAN IPv4 address
    * Enter the address of `10.0.17.23/24` 
    * We are using a 24 bit subnet mask, or `255.255.255.0`
    * For the WAN, the upstream gateway is `10.0.17.23`
    * Use the gateway as your IPv4 name server as well, so put `yes`
    * Put `no` for configuring the WAN interface via DHCP6 
    * Press `<ENTER>` to bypass the IPv6 configuration 
    * Respond `no` to revert to HTTP as the web GUI protocol 
      * This will use a secure https 
* Configure the LAN Interface
  * Select `2` to set Interface IP address
    * Select `1` to pick the LAN interface
    * Do not use DHCP to configure the WAN IPv4 address. 
    * Enter the new LAN Ipv4 address of `172.16.1.2` 
    * We are using a 24 bit subnet mask
    * There is no upstream LAN gateway, so press `<ENTER>`
    * Put `no` for configuring the LAN interface via DHCP6
    * Press `<ENTER>` to bypass the IPv6 configuration
    * Put `no` for the DHCP server on LAN
    * Respond `no` to revert to HTTP as the web GUI protocol
* Routing is set for FW01 

# Routing for all other systems
* Make sure the device is connected to the LAN interface via the external VM settings.
* When configuring the network settings:
  * Set the gateway to `172.16.1.2`
  * Post ADDS installation:
    * Set the preferred DNS servers to `172.16.1.7` and `172.16.1.6`
  * Post establishing the domain
    * Make sure the device is joined to the domain
* Set the hostnames and reboot
* Each system should be able to talk to one another and the internet