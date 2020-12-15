On DOCKER01:
* Create the file _/etc/cloud/cloud.cfg.d/99-disable-network-config.cfg_
  * Put `network: {config: disabled}` inside the file and save it
* Go to _/etc/netplan/50-cloud-init.yaml_ and edit the file to look like the following screenshot
![image](https://github.com/jacob-dinapoli/SYS265-FinalProject/raw/main/50-cloud-init.yaml.PNG)