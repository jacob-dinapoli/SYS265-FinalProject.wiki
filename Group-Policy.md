# GPO's
## Wallpaper GPO
* Open the GP Manager Tool
* Right-click the domain and select "Add new GPO"
* Name the GPO 
* Edit the GPO
* User Configuration >> Admin. Templates >> Desktop >> Desktop >> Desktop Wallpaper
* Enable the GP and give it he path to the .jpg file you wish to set
* Click OK
* Back on the Management window, Enforce the GPO and make sure Domain Users are in the groups
* run `gpupdate` on the effected systems to enable the change
## WKS Desktop & Home Dir push to DFS
* Launch _gpmc.msc_ from the search bar
* Right click and create a new domain GPO
  * Name it and click "OK"
* Right click the policy and edit it
  * Under "User Configuration" go to "Policies" → "Windows Settings" → "Folder Redirection"
  * Right click "AppData(Roaming)" and choose "Properties"
    * Set the Target to "Basic"
    * Target folder location → Create a folder for each issuer
    * Root path: \\cheese.local\dfsshare1\SYS265
    * Click "apply" and "ok"
  * Under "Computer Configuration" → "Policies" → "Administrative Templates": "System" → "User Profiles", find where it says "Set roaming profile path for all users logging into this computer"
    * Double-click and enable it
    * Path for user profiles: \\cheese.local\UserProfiles$\%Username%
## RDP enable
* In the GP Management window add a new GPO for RDP
* In the editor browse to: Computer Configuration >> Administrative Templates >> Windows Components >> Remote Desktop Services >> Remote Desktop Session Host >> Connections
* Enable the connections GPO and then apply 
* Enforce the GPO after and update the GP on the wks' 
* RDP to the other to test
## Linux Admin Group Sudoers
* On MGMT add a group and user to the group via AD Comps. and Users. window
* Open desired linux box and open the file `sudo nano /etc/sudoers`
* Add `%[domain]/[groupname] ALL=(ALL) ALL` to the end of the file
* Use `exit` till login is prompted
* log in via `[domain]\[user in group]` and enter the password
* If done correctly, the user should be able to sudo