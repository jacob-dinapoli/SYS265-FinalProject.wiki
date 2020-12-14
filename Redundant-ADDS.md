On MGMT01:
* Login to the domain as _cheese\administrator_
* On Server Manager, click on "Manage"
  * Click on "Add Roles and Features" to open the wizard
  * Under "Features" and "Role Administration Tools", check the boxes for ADDS and ADLDS Tools, DHCP Server Tools, DNS Server Tools, and File Services Tools
  * Default through the rest and install the features
* Looking at the Server Manager home screen again, click on the "Manage" tab again and "Add Servers"
  * Enter "ad01" into the search, select it, and add it to the list of managed servers

On AD02:
* Repeat the process of setting up the network, but this time add the system to the domain
* Install Active Directory and Domain Services with PowerShell again, but don't install the forest

On MGMT01:
* Repeat the process of adding AD02 to the list of managed servers