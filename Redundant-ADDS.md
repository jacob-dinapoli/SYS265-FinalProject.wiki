On MGMT01:
* Login to the domain as _cheese\administrator_
* On Server Manager, click on "Manage" and "Add Servers"
  * Enter "ad01" into the search, select it, and add it to the list of managed servers
* Click on the "Manage" tab again and "Add Roles and Features" to open the wizard
  * Under "Features" and "Role Administration Tools", check the boxes for ADDS and ADLDS Tools, DHCP Server Tools, DNS Server Tools, and File Services Tools
  * Default through the rest and install the features
  * You should be prompted to set this server (AD01) as the domain controller, which you want to do

On AD02:
* Repeat the process of setting up the network, but this time add the system to the domain
* Install Active Directory and Domain Services with PowerShell again, but don't install the forest

On MGMT01:
* Repeat the process of adding AD02 to the list of managed servers and adding the roles and features
  * When prompted, add AD02 to the current domain instead of promoting it to the domain controller.