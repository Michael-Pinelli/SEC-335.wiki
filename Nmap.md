# Helpful Nmap Commands
* **Use sudo for nmap commands**
* [Nmap options cheat sheet](https://hackertarget.com/nmap-cheatsheet-a-quick-reference-guide/)
* Grabs IP addresses from the output
```
grep -oE "\b([0-9]{1,3}\.){3}[0-9]{1,3}\b"
```
* -p (port/ports separated by commas. Range 1-6000) Ex: ```sudo nmap 192.168.0.0 -p 3389```
* -sT (Scan TCP ports only) Ex: ```sudo nmap -sT 192.168.0.0```
* -sU (Scan UDP ports only) Ex: ```sudo nmap -sU 192.168.0.0```
* -sV (Version scan) Ex: ```sudo nmap -sV 192.168.0.0```
* -A (Detect OS and services) Ex: ```sudo nmap -A 192.168.0.0```
