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

### Download an application onto utility01
Below is the playbook I used to download Firefox:

    ---
    - hosts: 172.16.1.16
      user: deployer
      sudo: yes
      vars:
        app_name: Firefox
        app_name_pretty: Firefox
        app_url: https://download.mozilla.org/?product=firefox-20.0&os=osx&lang=en-US
        installer_type: app
        install_method: dmg
        mount_path: /Volumes/Firefox/
      vars_files:
        - ../setup-vars.yaml
      tasks:
       - include: ../setup.yaml
       - include: ../install/$install_method.yaml

