
| Prerequisites                                 |
| --------------------------------------------- |
| Administrators Group on both pivot and target |

> [!NOTE] Pro Tips!
> This is only between Windows hosts!

---
# Set Up
Grab a SocksOverRDP binary from https://github.com/nccgroup/SocksOverRDP/releases
Grab a Proxifier binary from https://www.proxifier.com/

# Creating The Tunnel
Load the SocksOverRDP.dll using regsvr32.exe:
```cmd-session
regsvr32.exe SocksOverRDP-Plugin.dll
```

RDP into the pivot box and you will see a MessageBox confirming that the SocksOverRDP plugin is enabled and will listen on 127.0.0.1:1080. 

Transfer the SocksOverRDP-Server.exe to the pivot box and start it with admin privileges:
```
.\SocksOverRDP-Server.exe
```

On the attack box, confirm that 12.0.0.1:1080 is listening:
```
netstat -antb | findstr 1080
```

Start Proxifier and add a new SOCKS5 server at 127.0.0.1:1080. All traffic from applications on localhost will be pivoted through the pivot host.
# Running Tools
Run windows tools normally. Traffic will be routed via SOCKS5 RDP. You can reach all networks the pivot box can reach.