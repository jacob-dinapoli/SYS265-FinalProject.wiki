On AD01:
* Set up the network settings using the `sconfig` command
  * Enter `8` to open the network settings
    * Select the network adapter, and then `1` to set the IP address
      * Press `s` for a static IP, enter the address `172.16.1.7`, `<ENTER>` to use the default /24 subnet mask, then enter the default gateway
    * Set the DNS servers
      * Use the firewall address as the primary DNS server and `172.16.1.6` as the secondary
  * Return to the main menu and press `2` to change the computer name to `ad01-04`
  * Enter `13` to restart the computer
* When the system is done rebooting, login and type `powershell` into the command line to enter a PS Shell
  * Install the Active Directory and Domain Services with `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`
  * Install the domain Forest with `Install-ADDSForrest -DomainName cheese.local`, where "cheese.local" is the name you want your domain to have
* You should be able to log into the domain now

On Windows systems:
* Open a PowerShell session as an administrator
  * Type `Add-Computer -DomainName "cheese.local -Restart` and use the "cheese\administrator" credentials to log in
  * Double check that the DNS settings are set to the AD01 and AD02 IPs, and that the hostnames are set correctly
    * Restart the server if you changed the hostname

On CentOS systems:
* When using `nmtui` to edit the network settings, set the search domain to "cheese.local"
* Remember to set the hostname and restart the system

On Ubuntu systems:
* When editing the ".yaml" file under _etc/netplan/_ and configuring the network, add `search: cheese.local` under the "namespaces" category
* Change the name of the system with `hostnamectl` and restart