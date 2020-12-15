On DFS01 and DFS02:
* Configure the systems with the proper IPs, gateway, DNS servers, search domain, and hostname

On MGMT01:
* Go to "Manage" and "Add Servers"
  * Add both DFS servers to the list of managed servers
  * Right click both and install the "File Server" and "DFS Replication" roles 
* Right click DFS01 and go to "Computer Management"
  * Create a new share called "dfs1" and allow full access for admins, with read-only permissions for everyone else
  * Do the same for DFS02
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
    * Add "Folder Targets" of the shares you created earlier (\\dfs01-04\dfs1) and create replication groups
    * On the replication wizard, click "next" and make the primary member DFS01
      * Make sure it's set to "full mesh" topology
      * Everything should be green in the confirmation box and you're good to go