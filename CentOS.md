# CentOS
## Removing MAC address
* Nano ifcfg-eth0 with ```nano /etc/sysconfig/network-scripts/ifcfg-eth0```
* Remove HWADDR and UUID lines
* Change ONBOOT=no to yes
* Delete 70-persistent-net.rules with ```rm /etc/udev/rules.d/70-persistent-net.rules```
## Installing VMware tools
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
