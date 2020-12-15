On DFS01 and DFS02:
* Configure the systems with the proper IPs, gateway, DNS servers, search domain, and hostname

On MGMT01:
* Go to "Manage" and "Add Servers"
  * Add both DFS servers to the list of managed servers
  * Right click both and install the "File Server" and "DFS Replication" roles 
* "Add Roles and Features"
  * From "Features" go to "Role Administration Tools" → "File Services Tools" → check off "DFS Management Tools" 
  * From "Roles" go to "File and Storage Services" → "File and iSCSI Services" → check the boxes for "DFS Namespaces" and "DFS Replication"
  * Install these roles and features
* Click on the "Tools" tab and go to the "DFS Management Console"
  * Create a new namespace on MGMT01 
    * Name it “dfsshare”
    * Allow all users read and write permissions 
    * Make sure its a “Domain-based namespace”
  * Create a folder in the namespaces called “CHEESE” 
    * Add "Folder Targets" of the shares you created earlier and create replication groups