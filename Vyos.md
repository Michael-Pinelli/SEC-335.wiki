# Vyos
## Setting up vyos
### In configure
**ALWAYS REMEMBER TO COMMIT AND SAVE**
* Delete ethernet hw-id and restart the machine Ex: ```delete interfaces ethernet eth0 hw-id```
* Setup interfaces with ```set interfaces ethernet eth0 description "your_description"``` and ```set interfaces ethernet eth0 address 192.168.0.1/24```
* Set static route with ```set protocols route 0.0.0.0/0 next-hop 192.168.0.1```
* Set DNS with ```set system name-server dns_ip```
