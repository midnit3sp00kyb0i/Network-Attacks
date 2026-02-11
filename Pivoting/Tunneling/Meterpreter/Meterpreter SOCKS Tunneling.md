
| Prerequisites                         |
| ------------------------------------- |
| A meterpreter shell on the pivot host |

---

> [!NOTE] Description
> Once a meterpeter shell is gained on the pivot host, use Metasploit's post-exploitation routing module `socks_proxy` to configure a local proxy on our attack host. This allows routing traffic sent to the local SOCKS server through meterpreter.

# Permissions & Conditions
Before following the guide below, it is assumed that a meterpreter session has already been established on the pivot host.
### Identifying The Target
Establish the IP range of the internal network or the hosts that you would like to target. Ping sweeps can be done to do this:
Metasploit:
```shell-session
run post/multi/gather/ping_sweep RHOSTS=172.16.5.0/23
```
Bash:
```shell-session
for i in {1..254} ;do (ping -c 1 172.16.5.$i | grep "bytes from" &) ;done
```
Cmd:
```cmd-session
for /L %i in (1 1 254) do ping 172.16.5.%i -n 1 -w 100 | find "Reply"
```
Powershell:
```powershell-session
1..254 | % {"172.16.5.$($_): $(Test-Connection -count 1 -comp 172.16.5.$($_) -quiet)"}
```
> Note: It is possible that a ping sweep may not result in successful replies on the first attempt, especially when communicating across networks. This can be caused by the time it takes for a host to build its arp cache. In these cases, it is good to attempt our ping sweep at least twice to ensure the arp cache gets built.


# Configuring MSF's SOCKS Proxy
Run this from the attack host:
```shell-session
msf6 auxiliary(server/socks_proxy) > set SRVPORT 9050
SRVPORT => 9050
msf6 auxiliary(server/socks_proxy) > set SRVHOST 0.0.0.0
SRVHOST => 0.0.0.0
msf6 auxiliary(server/socks_proxy) > set version 4a
version => 4a
msf6 auxiliary(server/socks_proxy) > run
```
Confirm the proxy is running:
```shell-session
msf6 auxiliary(server/socks_proxy) > jobs

Jobs
====

  Id  Name                           Payload  Payload opts
  --  ----                           -------  ------------
  0   Auxiliary: server/socks_proxy
```
# Configure Proxychains
Add the following line to proxychains:
```shell-session
socks4 	127.0.0.1 9050
```
> Note: Depending on the version the SOCKS server is running, we may occasionally need to changes socks4 to socks5 in proxychains.conf.

# Configure SOCKS Routes
The following will cause traffic we send to localhost:9050 to go to the subnet we specify with `<subent>`. As we give a session, metasploit will configure these routes on the meterpreter instance:
```shell-session
msf6 > use post/multi/manage/autoroute

msf6 post(multi/manage/autoroute) > set SESSION 1
SESSION => 1
msf6 post(multi/manage/autoroute) > set SUBNET <subnet>
SUBNET => 172.16.5.0
msf6 post(multi/manage/autoroute) > run
```
This can also be done from within the meterpeter session:
```shell-session
run autoroute -s 172.16.5.0/23
```
Then run the following to list all active routes to confirm the route was added:
```shell-session
run autoroute -p
```
# Running Tools To Use This SOCKS Proxy
Run tools with proxychains like so to route traffic through the SOCKS proxy. Tools can only use full TCP connections:
```shell-session
proxychains nmap 172.16.5.19 -p3389 -sT -v -Pn
```
