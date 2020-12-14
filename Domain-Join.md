On AD01
* Set up the network settings using the `sconfig` command
  * Enter `8` to open the network settings
    * Select the network adapter, and then `1` to set the IP address
      * Press `s` for a static IP, enter the address `172.16.1.7`, `<ENTER>` to use the default /24 subnet mask, then enter the default gateway
    * Set the DNS servers
      * Use the firewall address as the primary DNS server and `172.16.1.6` as the secondary
  * Return to the main menu and press `2` to change the computer name to `ad01-04`
  * Enter `13` to restart the computer
