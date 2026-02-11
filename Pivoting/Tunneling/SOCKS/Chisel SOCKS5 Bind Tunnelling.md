


# Building
```shell-session
git clone https://github.com/jpillora/chisel.git
cd chisel
go build
```


# Creating The Tunnel
Transfer the chisel binary to the pivot host:
```shell-session
scp chisel ubuntu@10.129.202.64:~/
```
Start the chisel server on port 1234 with SOCKS5 on pivot host:
```shell-session
./chisel server -v -p 1234 --socks5
```
Start the chisel client on the attack box by supplying the IP of the chisel server  and port:
```shell-session
./chisel client -v 10.129.202.64:1234 socks
```
> Chisel currently starts on port 1080 by default but check the output of the command to see where it started. This is probably configurable. 

Configure proxychains to forward to the port that chisel listens on (in this case 1080):
```shell-session
socks5 127.0.0.1 1080
```
# Using Tools
You may now use any tool with proxychains:
```shell-session
proxychains -f ~/proxychains.conf xfreerdp /v:172.16.5.19 /u:victor /p:pass@123
```

