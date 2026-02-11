# Host Enumeration
## Ping Sweeps
Use fping against a subnet:
```shell-session
fping -asgq 172.16.5.0/23
```
nmap ICMP echo:
```
nmap --disable-arp-ping -n -PE -sn -asgq 172.16.5.0/23 
```
nmap ICMP mask:
```
nmap --disable-arp-ping -n -PE -sn -asgq 172.16.5.0/23 
```

# Port Discovery

> [!NOTE] Instruction
> As the list of techniques goes down further, there will be more evasive and sneaky techniques. If you need evasive and sneaky techniques, start from the bottom.


# System Info Enumeration
## Ping Analysis
## Automated
## nmap
```
nmap <host> -O 
```