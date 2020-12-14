# Creating domain users
AD01 via MGMT01:
* Right click the AD01 server on Server Manager and go to "Active Directory User and Computers"
  * Open your forest and right click on "Users"
    * Create a normal domain user and a named domain admin user, who you add to the "Domain Admins" group
  * Click on the forest again and then click the refresh button

# DNS Forward and Reverse Lookup Zones
Still on MGMT01:
* Right click AD01 again and go to "DNS Manager"
  * Add a Reverse Lookup Zone for the network 
  * Click on the domain under "Forward Lookup Zones" and add `A or AAAA (Host)` records for every machine in the system
    * Check the box to "add an associated PTR record" for the host records you are creating