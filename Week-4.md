# 09/19/21
## [Nmap](https://github.com/Michael-Pinelli/SEC-335/wiki/Nmap)

## Added to [Nmaptocsv](https://github.com/Michael-Pinelli/SEC-335/wiki/Nmaptocsv)
* Output nmap command to a .txt file Ex: ```sudo nmap -Pn -sV --top-ports=50 -oG 192.168.0.0.txt 192.168.0.0```
* Take .txt file and covert the output to a csv capable copy and paste Ex: ```sudo nmaptocsv -i 10.0.5.22.txt -d ","```

## Added to [Gzip](https://github.com/Michael-Pinelli/SEC-335/wiki/Gzip)
* Unzip using gzip Ex: ```gunzip yourfile.txt.gz```

## Added to [Easy File Transferring](https://github.com/Michael-Pinelli/SEC-335/wiki/Easy-File-Transferring)
### Machine with file on it
* Go to the directory the file is in using cd Ex: ```cd Desktop```
* Enter the following command ```python3 -m http.server {port-to-use}```

### New Machine
* Use the following command to grab the file you want ```wget http://{ip-of-machine-with-file}:{port-used}/{filename-with-extension}```

## Added to [Compile Exploit and Execute](https://github.com/Michael-Pinelli/SEC-335/wiki/Compile-Exploit-and-Execute)
### Commands
* Use the following command to compile the exploit into an executable file ```gcc {filename} -o {exploit-name-of-choice} -lpthread -lcrypt}```
* Execute the exploit with ```./{filename}```

## Added to [Hydra](https://github.com/Michael-Pinelli/SEC-335/wiki/Hydra)
### How to Use
* To start a hydra brute force use ```hydra -l {user-login-name} -P {password-file} {ip-you-want-to-attack} -t {1-64} {method(ssh/http/etc)}```

## Added to [Searchsploit](https://github.com/Michael-Pinelli/SEC-335/wiki/Searchsploit)
### Commands
* Search for an exploit Ex: ```searchsploit Linux Kernel 2.6```
* Pull exploit file to your current directory with ```searchsploit -m {exploit-file-number}```