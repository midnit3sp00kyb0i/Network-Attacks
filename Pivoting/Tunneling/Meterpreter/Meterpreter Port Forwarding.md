
| Prerequisites                         |
| ------------------------------------- |
| A meterpreter shell on the pivot host |

---

> [!NOTE] Description
> Once we have meterpreter session established on the pivot host, we can set up static port forwarding from within the meterpreter shell by asking it to open a listener on our attack host and forward traffic from here to a static address and port.

# Forwarding
```shell-session
portfwd add -l 3300 -p 3389 -r 172.16.5.19
```
The above command requests the Meterpreter session to start a listener on our attack host's local port (`-l`) `3300` and forward all the packets to the remote (`-r`) Windows server `172.16.5.19` on `3389` port (`-p`) via our Meterpreter session. Now, if we execute xfreerdp on our localhost:3300, we will be able to create a remote desktop session.
# Running Tools
Any tool that we would like to run against the address and port we are forwarding too, we just need to write the command as if we were going to run it directly against that address and port, but then replace the address and port with locahost and our local listening port:
```shell-session
xfreerdp /v:localhost:3300 /u:victor /p:pass@123
```

