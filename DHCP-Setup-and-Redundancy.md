On DHCP01:
* Configure the network with the proper IP, gateway, DNS servers, search domain, and hostname
* Install and configure DCHP
  * run `yum update -y` to bring all packages up to date
  * `yum install dhcp -y` to install the package
  * edit the _dhcp.config_ file located in _etc/dhcp/_ (it's empty by default) and enter the following information
  - ` subnet 172.16.1 netmask 255.255.255.0 {`
  - ` range 172.16.1.151 172.16.1.200;       `
  - ` option routers 172.16.1.2; `