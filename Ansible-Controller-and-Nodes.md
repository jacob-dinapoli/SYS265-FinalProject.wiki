Systems Administration 1 featured a very short introduction to Automation of Linux Administration using Ansible.  We will extend this in Systems Administration 2, to include more advanced topics as well as the inclusion of Windows.  We will control our heterogeneous server environment using Ansible on Ubuntu(mgmt02).

### Controller (mgmt02)
* Create the sudo user controller
* `adduser controller`
* `usermod -aG sudo controller`

### Deployers (dhcp01 and dhcp02)
* Create the sudo user deployer
* `adduser deployer`
* `usermod -aG wheel deployer`

### Installing Ansible
Type the following commands on controller:

    # `sudo apt-add-repository ppa:ansible/ansible`
    # `sudo apt-get update`
    # `sudo apt-get install sshpass ansible -y`
    # `sudo apt-get install python-pip python-setuptools -y`
    # `sudo pip install wheel pywinrm pywinrm[kerberos]`

As the deployer user on controller, create an RSA keypair with a passphrase protected private key and using ssh-copy-id, then add deployer@controller's public key to the deployer accounts on ansible1 and ansible2.

    # `eval $(ssh-agent)`
    # `ssh-add -t 14400`
    # `ssh 172.16.1.10`
    # `ssh 172.16.1.11`

### Install Windows Users
I ran into problems with this one, but I created a ansible playbook which is below.

    - name: Ensure user bob is present
      ansible.windows.win_user:
        name: bob
        password: Badpassword123!
        state: present
        groups:
          - Users

    - name: Ensure user bob is absent
       ansible.windows.win_user:
         name: bob
         state: absent



