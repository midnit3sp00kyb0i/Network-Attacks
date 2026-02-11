# BASH
```
for i in {1..255}; do ping -c 3 172.16.5.$i | grep -i "bytes from" ; done
```

# CMD
```
for /l %i in (1,1,255) do ping -n 1 192.168.0.%i | find /i "Reply"
```
# PowerShell
```
1..254 | % {"172.16.6.$($_): $(Test-Connection -count 1 -comp 172.16.6.$($_) -quiet)"}
```