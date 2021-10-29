# Wireguard
## On kali
* Install wireguard with ```sudo apt install wireguard```
* Change to root user with ```sudo -i```
* Go to wireguard directory with ```cd /etc/wireguard```
* Use the following commands
```umask 077```
```wg genkey | tee privatekey | wg pubkey > publickey```
## On Vyos 
**ALWAYS REMEMBER TO COMMIT AND SAVE**
* Generate keypair with ```generate wireguard default-keypair```
* Configure with ```configure```
* Set interfaces with ```set interfaces wireguard wg0 private-key default```
* Set address with ```set interfaces wireguard wg0 address ip_address/24```
* Set peer with ```set interfaces wireguard wg0 peer namegoeshere allowed-ips 'allowed_ip_here'``` and ```set interfaces wireguard wg0 peer namegoeshere pubkey keygoeshere```
* Set port with ```set interfaces wireguard wg0 port port_here```

