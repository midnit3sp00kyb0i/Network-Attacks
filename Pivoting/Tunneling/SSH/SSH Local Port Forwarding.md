
| Prerequisites                    |
| -------------------------------- |
| SSH on other machine             |
| User credentials for SSH service |

---
# Permissions & Conditions
- Have valid creds for SSH authentication on remote host.
- Have a service you want to connect to on the remote host.
- Have SSH installed on local and remote host.

> [!NOTE] Description
> SSH local port forwarding is the act of tunneling arbitrary TCP data within an SSH connection from machine A to machine B. Two listeners are created locally on machine A: the local SSH service, and the forwarded port. One listener exists remotely on machine B, which is the remote SSH service, and there will be a target service on that machine which traffic is forwarded to. Once the tunnel is set up with the following command:
> ```
> ssh -L 8080:localhost:80 user@remote
> ```  
> any traffic which is sent to local port 8080 on machine A, will be forwarded to the local SSH service on local port 22 on local machine A and out to the remote SSH service on remote port 22 on remote machine B. From here it will be forwarded to port 80 on remote machine B.
>
> #### What problem does this solve?
> We can connect to any service we want on the local machine with a closed port and probably most of the ones that are filtered.
>
> #### In Depth Explanation
> The primitive that makes this possible is a specific type of SSH message called `direct-tcpip`. This message takes two operands: a destination IP and a destination port. This instructs the receiving SSH server to open a TCP connection to the address and port specified and relay all further bytes to this address and port. In this case, the IP is localhost and the port is which ever is specified.

![[SSH Local Portforwarding.png]]

# Having Multiple Forwards
For every `-L` flag provided, SSH will create another forward:
```
ssh -L 8080:localhost:80 1234:localhost:445 user@remote
```
This creates 2 forwards.