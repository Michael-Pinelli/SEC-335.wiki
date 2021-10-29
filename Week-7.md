# 10/17/21
# Added to [Wireguard](https://github.com/Michael-Pinelli/SEC-335/wiki/Wireguard)
## Wireguard
### On Kali
* Install wireguard with ```sudo apt install wireguard```
* Change to root user with ```sudo -i```
* Go to wireguard directory with ```cd /etc/wireguard```
* Use the following commands
```umask 077```
```wg genkey | tee privatekey | wg pubkey > publickey```
### On Vyos 
**ALWAYS REMEMBER TO COMMIT AND SAVE**
* Generate keypair with ```generate wireguard default-keypair```
* Configure with ```configure```
* Set interfaces with ```set interfaces wireguard wg0 private-key default```
* Set address with ```set interfaces wireguard wg0 address ip_address/24```
* Set peer with ```set interfaces wireguard wg0 peer namegoeshere allowed-ips 'allowed_ip_here'``` and ```set interfaces wireguard wg0 peer namegoeshere pubkey keygoeshere```
* Set port with ```set interfaces wireguard wg0 port port_here```
### On Kali
* Make a wg0.conf with ```nano wg0.conf```
* Use the following config
```
[Interface]
PrivateKey = private_key_here
Address = ip_here
[Peer]
PublicKey = public_key_here
EndPoint = ip_here:port_here
AllowedIPs = allowed_ips_here
```
# Added to [CentOS](https://github.com/Michael-Pinelli/SEC-335/wiki/CentOS)
## CentOS
### Removing MAC address
* Nano ifcfg-eth0 with ```nano /etc/sysconfig/network-scripts/ifcfg-eth0```
* Remove HWADDR and UUID lines
* Change ONBOOT=no to yes
* Delete 70-persistent-net.rules with ```rm /etc/udev/rules.d/70-persistent-net.rules```
### Installing VMware tools
* Start the install in the VMware application
* Move into CentOS environment
* Use the following commands
```cd /mntd```
```cp your_vmware_tools_file /tmp```
```cd /tmp```
```tar xf your_vmware_tools_file```
```cd vmware-tools-distrib/```
```chmod +x vmware-install.pl```
```./vmware-install.pl```
* Use default options

# Added to [Vyos](https://github.com/Michael-Pinelli/SEC-335/wiki/Vyos)
## Vyos
### Setting up vyos
#### In configure
**ALWAYS REMEMBER TO COMMIT AND SAVE**
* Delete ethernet hw-id and restart the machine Ex: ```delete interfaces ethernet eth0 hw-id```
* Setup interfaces with ```set interfaces ethernet eth0 description "your_description"``` and ```set interfaces ethernet eth0 address 192.168.0.1/24```
* Set static route with ```set protocols route 0.0.0.0/0 next-hop 192.168.0.1```
* Set DNS with ```set system name-server dns_ip```
### Setting up SSH
#### In configure
**ALWAYS REMEMBER TO COMMIT AND SAVE**
* Set listen address with ```set service ssh listen-address nat_interface_ip```
### Setting up DHCP
#### In configure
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
