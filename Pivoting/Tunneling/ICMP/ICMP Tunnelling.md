

| Prerequisites                                 |
| --------------------------------------------- |
| Firewalls must allow pings and ping responses |
| pivot host must have SSH                      |

> [!NOTE] Pro Tips!
> Can be used for local or remote forwarding!

---

> [!NOTE] Description
> ptunnel-ng intercepts local TCP streams, splits the stream into chunks and wraps them in UDP ICMP packets and sends them to the server. We can establish an TCP over UDP connection to ssh through this and then establish a seccond tunnel through this with SSH SOCKS dynamic tunneling.



# Building
Clone the repo:
```shell-session
git clone https://github.com/utoni/ptunnel-ng.git
```
Build with autogen.sh:
```shell-session
sudo ./autogen.sh 
```
Alternatively build the static binary:
```
sudo apt install automake autoconf -y
cd ptunnel-ng/
sed -i '$s/.*/LDFLAGS=-static "${NEW_WD}\/configure" --enable-static $@ \&\& make clean \&\& make -j${BUILDJOBS:-4} all/' autogen.sh
./autogen.sh
```

# Creating The Tunnel
Transfer the binary to the pivot host:
```shell-session
scp -r ptunnel-ng ubuntu@10.129.202.64:~/
```
Start the server on the pivot host. `-r` specifies the IP that TCP traffic should be forwarded to once it has been unwrapped from the ICMP tunnel by the server (the target), and `-R` is the port:
```shell-session
sudo ./ptunnel-ng -r10.129.202.64 -R22
```
Start the client on the attack host. `-p` specifies the IP of the ptunnel-ng server, `-l` specifies the local port on the attack box to listen on (where to send all traffic you want forwarded), `-r` specifies the IP that TCP traffic should be forwarded to once it has been unwrapped from the ICMP tunnel by the server (the target), and `-R` is the port: 
```shell-session
sudo ./ptunnel-ng -p10.129.202.64 -l2222 -r10.129.202.64 -R22
```
# Running Tools
You can run tools as normal and the traffic will be forwarded to the target host.