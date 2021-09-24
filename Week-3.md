# 09/12/2021 - Week 3

## Notes
* Script parameter for Linux is $1, $2, etc...
* Script parameter for Windows $args[0], $args[1], etc...
* Use -vc (Virtual Scan Mode) to scan using TCP for nslookup Ex: ```nslookup -vc 192.168.0.0 192.168.1.0```

## Issues
* Enable PowerShell scripting with this command: ```Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy Unrestricted```

## Scripts
* [Port Scanner 2](https://github.com/Michael-Pinelli/SEC-335/blob/main/Week%203/portscanner2.sh)
* [Kali DNS Resolver](https://github.com/Michael-Pinelli/SEC-335/blob/main/Week%203/dns-resolver.sh)
* [Windows DNS Resolver](https://github.com/Michael-Pinelli/SEC-335/blob/main/Week%203/dns-resolver.ps1)