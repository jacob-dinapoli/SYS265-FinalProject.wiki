| Requirement | Test | Expected Results | Actual Results | Pass/Fail? |
| ----------- | ---------- | ---------- | ---------- | ---------- |
| 1. ADDS/Redundancy | Shut down the opposing to see if it still runs | For ADDS is to retain | ADDS retained | Pass |
| 2. DHCP/Redundancy | None | For it to work | Doesn't work | Fail |
| 3. Ansible for all linux boxes | Check ansible controller nodes | Linux boxes are listed in nodes | All the boxes are listed | Pass |
| 4. Util has ansible downloaded software | Show the software in action | Software works | Downloaded Firefox onto the util01 machine with ansible | Pass |
| 5. MGMT1, AD1/2, WKS1/2, DFS1/2 on domain workstations | Check Comps. & Users window for joined boxes | Have all listed there | All listed present | Pass |
| 6. AD Sec. Admins group | Show that there is a Sec. Admin  | User able to sudo | User was able to sudo | Pass |
| 7. Docker up | Open web interface on MGMT | To access the web interface | Was able to access the web page | Pass |
| 8. GP to allow WK1 RDP to WK2 | Test the RDP capability | Should be able to RDP | RDP connection was successfully established | Pass |
| 9. GP wallpaper force | Show the policy is present | Policy is present | Policy is made and present | Pass |
| 10. WK1/2 DFS profiles & home dir | Show backed-up dirs | Dirs in backup folder | Policy is created and present  | Pass |
| 11. Ansible install APT package | Test Ubuntu download | Ubuntu download downloads | The playbook worked, but it was not able to send to the deployers | Fail |
| 12. Ansible install yum package | Test centos download | Centos download downloads | Kept getting error within the playbook | Fail |
| 13. Ansible user creation on local linux | Create linux user via ansible | Linux user is created | Was able to create a new user with ansible on dhcp01 called _newuser_ | Pass |
| 14. Ansible create windows domain admin user | Create Windows domain admin user | Admin user created | Cannot get ansible to create new windows domain user. | Fail |