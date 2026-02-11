# Viewing All Port Forwarding Rules
```cmd-session
netsh.exe interface portproxy show v4tov4
```
# Port Forwarding To Remote Host
```cmd-session
netsh.exe interface portproxy add v4tov4 listenport=8080 listenaddress=10.129.15.150 connectport=3389 connectaddress=172.16.5.25
```
