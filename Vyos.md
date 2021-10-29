# Vyos
## Setting up vyos
### In configure
**ALWAYS REMEMBER TO COMMIT AND SAVE**
* Delete ethernet hw-id and restart the machine Ex: ```delete interfaces ethernet eth0 hw-id```
* Setup interfaces with ```set interfaces ethernet eth0 description "your_description"``` and ```set interfaces ethernet eth0 address 192.168.0.1/24```
* Set static route with ```set protocols route 0.0.0.0/0 next-hop 192.168.0.1```
* Set DNS with ```set system name-server dns_ip```
## Setting up SSH
### In configure
**ALWAYS REMEMBER TO COMMIT AND SAVE**
* Set listen address with ```set service ssh listen-address nat_interface_ip```
## Setting up DHCP
### In configure
**ALWAYS REMEMBER TO COMMIT AND SAVE**
* Use the following commands
```set service dhcp-server global-parameters 'local-address ip_address;'```
```set service dhcp-server shared-network-name DHCPPOOL authoritative```
```set service dhcp-server shared-network-name DHCPPOOL subnet ip_address/24 default-router 'ip_address'```
```set service dhcp-server shared-network-name DHCPPOOL subnet ip_address/24 name-server 'ip_address'```
```set service dhcp-server shared-network-name DHCPPOOL subnet ip_address/24 domain-name 'range.local'```
```set service dhcp-server shared-network-name DHCPPOOL subnet ip_address/24 lease '86400'```
```set service dhcp-server shared-network-name DHCPPOOL subnet ip_address/24 range POOL1 start 'first_ip_in_range'```
```set service dhcp-server shared-network-name DHCPPOOL subnet ip_address/24 range POOL1 stop 'last_ip_in_range'```
