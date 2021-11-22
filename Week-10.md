# Week 10
# Permission Vulnerabilities Search Techniques
* Find an suid program with ```find / -user root -perm -4000 -print 2> /dev/null```
* Find a world writable file with ```find / -writable -type f -print 2> /dev/null```