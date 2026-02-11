| Prerequisites                    |
| -------------------------------- |
| SSH on other machine             |
| User credentials for SSH service |

> [!NOTE] Pro Tips!
> You can only run scans that create full TCP connections and tools that operate over TCP! Meaning you must use `nmap` full TCP scans! Always test first with `proxychains4 -f ~/proxychains4.conf nc -vz -w 6 172.16.5.19 3389`! If `/etc/proxychains4.conf` is already present , `socks4 127.0.0.1 9050` may already be set and may cause many issues!  

https://www.host-telecom.com/guides/error-unable-to-use-key-file-when-using-putty/
please dont again create proxychains.conf

---

> [!NOTE] Description
> To dynamically tunnel traffic for arbitrary destinations over SSH, the following command is used on Linux:
> ```shell-session
>ssh -D 9050 ubuntu@<pivot host>
>```
>The following command is used on Windows:
>```cmd-session
>plink -ssh -D 9050 ubuntu@<pivot host>
>```
> This creates a SOCKS4 listener on port 9050 which forwards TCP traffic to the local SSH client. The SSH client reads source and destination from the SOCKS4 packets, and sends a new `direct-tcpip` message for each new destination. This allows TCP traffic made up of packets intended for multiple different destinations to be tunnelled over a single SSH connection to the remote host. When used in conjunction with `proxychains`, tools can be run locally which can reach subnets our local machine does not have access to.


# Creating A Tunnel
```shell-session
ssh -D 9050 ubuntu@10.129.202.64
```
# Using Proxychains (or Proxifier) To Forward
## Proxychains

> [!NOTE] A word of caution!
>  If `/etc/proxychains4.conf` is already present , `socks4 127.0.0.1 9050` may already be set and may cause many issues! The best thing to do is `cp /etc/proxychains4.conf ~` and then run `proxychains` with `-f ~/proxychains4.conf`. 
>  
>  If you are STILL HAVING ISSUES, remember if you don't rely on dynamic forwarding, you can use SSH remote forwarding with a fixed destination IP and port.

Alter the `proxychains` configuration file located at `/etc/proxychains.conf` to proxy traffic via the SOCKS4 listener port. In this example that is 9050:
```shell-session
tail -4 /etc/proxychains.conf

# meanwile
# defaults set to "tor"
socks5 	127.0.0.1 9050
```

Now tools can be run with `proxychains` and traffic will be forwarded to the SOCKS listener which will be tunnelled and routed by SSH. Test with `nc` first because these kind of proxys can be slippery.
```
proxychains -f ~/proxychains4.conf nc -vz -w 6 172.16.5.19 3389
```

> Note that any tools used must create full TCP connections!

nmap:
```shell-session
proxychains -f ~/proxychains4.conf nmap -v -sn 172.16.5.
proxychains -f ~/proxychains4.conf nmap -v -Pn -sT 172.16.5.19
```
metasploit
```shell-session
proxychains -f ~/proxychains4.conf msfconsole
```
xfreerdp:
```shell-session
proxychains -f ~/proxychains4.conf xfreerdp /v:172.16.5.19 /u:victor /p:pass@123
```
## Proxifier
On Windows, [Proxifier](https://www.proxifier.com) can be used to start a SOCKS tunnel via the SSH session created. Create a profile and provide the configuration for the SOCKS server started by Plink on port 9050. 
![[reverse_shell_9.png]]
After configuring the SOCKS server for `127.0.0.1` and port 9050, we can directly start `mstsc.exe` to start an RDP session with a Windows target that allows RDP connections.
