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

# Added to [Wireguard](https://github.com/Michael-Pinelli/SEC-335/wiki/Wireguard)