## Important Commands
* Grabs IP addresses from the output
```
grep -oE "\b([0-9]{1,3}\.){3}[0-9]{1,3}\b"
```
* Use sudo when using nmap (if not nmap may say an IP is down)
* Ping a range of IPs with nmap
```
sudo nmap -sn 192.168.0.1-254
```
* Ping a range of IPs using fping
```
fping -s -g 192.168.0.1 192.168.0.254
```