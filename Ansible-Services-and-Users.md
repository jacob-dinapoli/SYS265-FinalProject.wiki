### Install a yum package 
Below is the playbook we used for the yum package installation:

    ---
      - name: install the latest version of Apache
        yum: 
          name: httpd
          state: latest

### Install an apt package
Below is the playbook we used for the apt package installation:

    ---
      - name: install apt package on all hosts
        hosts: "172.16.1.10, 172.16.1.11"
        tasks:
          - name: install php7.2
            yum:
              name: php7.2
              state: present
              update_cache: true
            become: true

### Add a new Linux local user with Ansible
SSH into the 172.16.1.10

    ssh 172.16.1.10
    sudo useradd newuser

