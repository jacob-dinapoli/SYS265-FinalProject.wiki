On DOCKER01:
* Create the file _/etc/cloud/cloud.cfg.d/99-disable-network-config.cfg_
  * Put `network: {config: disabled}` inside the file and save it
* Go to _/etc/netplan/50-cloud-init.yaml_ and edit the file to look like the following screenshot
![image](https://github.com/jacob-dinapoli/SYS265-FinalProject/raw/main/50-cloud-init.yaml.PNG)
* `netplan generate` and `netplan apply` to save and apply the configuration
* When changing the hostname, make sure to edit _etc/hosts/_ 
  * Also edit the _etc/cloud/cloud.cfg_ file to set "preserve_hostname" to "true"
* Restart the machine
* Install docker
  * `apt update -y` to update all packages
  * Install packages with `apt install apt-transport-https ca-certificates curl software-properties-common -y`
  * Add GPG key to docker repo with `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`
  * Add docker repo to APT sources using `add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic stable"`
* Make sure you're installing from the docker repo instead of the default Ubuntu repo and type `apt-cache policy docker-ce`
  * Install docker with `apt install docker-ce -y`
  * Check docker is working with `systemctl status docker`
* Enable docker commands without sudo
  * `usermod -aG docker root`
  * Double check root user is in the docker group with `id -nG`
  * Type `docker info` to get information about your docker containers
    * Note: default root directory is _var/lib/docker_
* Install the docker compose package 
  * `apt install docker-compose -y`

### Installing Wordpress
* Create a new directory for the wordpress project (ex: /home/deployer/cheese_wp)
* Edit _/etc/default/docker_
  * Uncomment line `#DOCER_OPTS="--dns 8.8.8.8 --dns 8.8.4.4"` and add `--iptables=false` inside the quotation marks
* Install the `mysql-server` package
* Create "docker-compose.yml" within your wordpress directory and make it look like this screenshot
![image](https://github.com/jacob-dinapoli/SYS265-FinalProject/raw/main/docker-compose.yml.PNG)
* Create the "wordpress" database in mysql
  * `sudo mysql -u root -p`
  * `create database wordpress;` where "wordpress" can be any name for the database
  * Other helpful commands: `show databases;` `docker-compose down -v` 
* Make sure ports 8000/tcp and 80/tcp are enabled through your firewall permanently
* Reload firewall and restart docker server 
* Start a docker shell in the background for the wordpress database with `docker-compose up -d`
* Use a one of the WKS machines to browse to "http://docker01-cheese:8000/" 
  * Go through the setup wizard to create the wordpress page