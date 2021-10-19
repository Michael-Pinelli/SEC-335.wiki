# 10/10/21
## Thoughts on Week
* No real issues or trouble during lab
* Hashing takes a bit of time. So make sure you give ample amount of time to do it.
* I prefer Jack the Ripper over hashcat based on the ease of use

## Added to [Password Cracking](https://github.com/Michael-Pinelli/SEC-335/wiki/Password-Cracking)
### Tips
* Linux hashing algorithm based on hash
* $1$ is MD5
* $2a$ is Blowfish
* $2y$ is Blowfish
* $5$ is SHA-256
* $6$ is SHA-512

### Jack The Ripper
#### Unshadow
* To combine the passwd and shadow files so JTR can read it use ```unshadow passwd.txt shadow.txt > hashed.txt```
#### Cracking Hashes Using JTR
* Once you have the hashed.txt use ```john hashed.txt```
* I used a different word list. To do this add ```-wordlist="wordlist directory"```
* My command looked like ```john hashed.txt -wordlist="/usr/share/wordlists/rockyou.txt"```

### Hashcat
* Hashcat only need the shadow file. Ex: ```hashcat -m 1800(SHA-512) -a 0 -o cracked.txt shadow.txt /usr/share/wordlists/rockyou.txt``` 
* -o (output to a file)
* -a (attack mode)