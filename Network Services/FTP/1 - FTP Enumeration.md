# Fingerprinting
```shell-session
sudo nmap -sC -sV -p 21 192.168.2.142 
```
# Misconfgurations
## Anonymous Authentication
```shell-session
ftp 192.168.2.142    

Connected to 192.168.2.142.
220 (vsFTPd 2.3.4)
Name (192.168.2.142:kali): anonymous
331 Please specify the password.
Password:
230 Login successful.
```