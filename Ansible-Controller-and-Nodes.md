Systems Administration 1 featured a very short introduction to Automation of Linux Administration using Ansible.  We will extend this in Systems Administration 2, to include more advanced topics as well as the inclusion of Windows.  We will control our heterogeneous server environment using Ansible on Ubuntu(mgmt02).

### Controller (mgmt02)
* Create the sudo user controller
* adduser controller
* usermod -aG sudo controller

### Deployers (dhcp01 and dhcp02)
* Create the sudo user deployer
* adduser deployer
* usermod -aG wheel deployer

### Installing Ansible
* Type the following commands on controller:

   # sudo apt-add-repository ppa:ansible/ansible
   # sudo apt-get update

