# 09/19/21
## Added to [Nmaptocsv](https://github.com/Michael-Pinelli/SEC-335/wiki/Nmaptocsv)
* Output nmap command to a .txt file Ex: ```sudo nmap -Pn -sV --top-ports=50 -oG 192.168.0.0.txt 192.168.0.0```
* Take .txt file and covert the output to a csv capable copy and paste Ex: ```sudo nmaptocsv -i 10.0.5.22.txt -d ","```

## Added to [Gzip](https://github.com/Michael-Pinelli/SEC-335/wiki/Gzip)
* Unzip using gzip Ex: ```gunzip yourfile.txt.gz```