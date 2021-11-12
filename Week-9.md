# 10/31/2021

# Added to [Exploiting Gloin](https://github.com/Michael-Pinelli/SEC-335/wiki/Exploiting-Gloin)
## Exploiting Gloin

### Target IP: 10.0.5.31
* [Screenshot](https://gyazo.com/96b82bb84f354e7b47418eab0719a944)

### Open Ports: 22, 443, 3389
* [Screenshot](https://gyazo.com/9c2dd100bb31669f1780133c121519e8)

### Vulnerability
* I was able to exploit the webpage via the admin login at ```https://10.0.5.31/entrance_exam/login.php``` and gain access using ```admin' or '1'='1``` as the username and password. This was just the start.

### Achieving a foothold
* Once gaining access using the exploit it was time to do some research. The application running on the website was an open source webpage. After identifying which specific one it was I used exploitdb to search for known exploits. I then found one that uses the following link: ```https://10.0.5.31/entrance_exam/take_exam.php?id=%27+UNION+SELECT+1,username||%27;%27||password,3,4,5,6,7+FROM+admin_list;``` This outputs the admin password, but it is hashed.

### Achieving root access
* Once I got the password I was able to un hash it with a simple website called crackstation.com, this was also one of the first ones to pop up after a simple google search. The un-hashed admin password is: ```dr@g0nf0rce```. Then I used ssh to login under the Administrator user and that password. Voila I now have access.

### Flags
* [Screenshot](https://gyazo.com/dde8adf4bdbe743b41ffee642eda5e03)

### Mitigating vulnerabilities
* A great way to mitigate something like this is to verify the inputs that are being put in. By verifying the input you can easily take the simple exploit that was used here and stop it from happening.

# Reflection
* Nothing exactly got me stuck
* The hardest part was figuring out what link to use to get the admin password
* Overall very fair lab considering everything we learned