
---
# Mail Server Name
# Dig
```shell-session
dig mx <domain> | grep "MX" | grep -v ";"
```
## host
```shell-session
host -t MX <domain>
```
# Mail Server IP Identificaiton
Once you have the mailserver hostnames, get their A records:
## Dig
```
dig A <mail server>
```
## Nslookup
```
nslookup --type=A <mail server>
```

```