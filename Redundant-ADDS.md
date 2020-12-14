On MGMT01:
* Login to the domain as _cheese\administrator_
* On Server Manager, click on "Manage"
  * Click on "Add Roles and Features" to open the wizard
  * Under "Features" and "Role Administration Tools", check the boxes for ADDS and ADLDS Tools, DHCP Server Tools, DNS Server Tools, and File Services Tools
  * Default through the rest and install the features
* Looking at the Server Manager home screen again, click on the "Manage" tab again and "Add Servers"
  * Enter "ad01" into the search, select it, and add it to the list of managed servers
