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
