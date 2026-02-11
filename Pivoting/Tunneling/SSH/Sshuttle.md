| Prerequisites                    |
| -------------------------------- |
| SSH on other machine             |
| User credentials for SSH service |

---

> [!NOTE] Description
> `Sshuttle` automates the creation of routes with iptables and adding pivot rules for the remote host so that traffic destined for specified subnets automatically gets tunnelled via SSH.

# Permissions & Conditions
Install `Sshuttle`:
```shell-session
sudo apt-get install sshuttle
```
# Tunneling
To use shuttle, just provide SSH credentials and the SSH server's IP, and also supply the subnet that you would like all traffic to be tunnelled via SSH for:
```shell-session
sudo sshuttle -r ubuntu@10.129.202.64 172.16.5.0/23 -v 
```
In the above command, ubuntu@10.129.202.64 is the user and IP of the SSH server, and 172.16.5.0/23 is the subnet that any traffic destined for it from our machine should be tunnelled via SSH.
# Using Tools
Once this is completed, any traffic for specified subnets will be tunnelled automatically so we can run tools normally:
```shell-session
sudo nmap -v -A -sT -p3389 172.16.5.19 -Pn
```
This will be tunnelled automatically.