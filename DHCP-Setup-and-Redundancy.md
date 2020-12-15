On DHCP01:
* Configure the network with the proper IP, gateway, DNS servers, search domain, and hostname
* Use `realm join --user=administraor cheese.local` to join the domain properly, and `realm list` to make sure you're joined
* Install and configure DCHP
  * run `yum update -y` to bring all packages up to date
  * `yum install dhcp -y` to install the package
  * edit the _dhcp.config_ file located in _etc/dhcp/_ (it's empty by default) and enter the following information
    * ![image](https://github.com/jacob-dinapoli/SYS265-FinalProject/raw/main/dhcp.conf.PNG)
  * start and enable the dhcp service

On DHCP02:
* Do everything you did on DHCP01, except set the range to `172.16.1.201 172.16.1.250`