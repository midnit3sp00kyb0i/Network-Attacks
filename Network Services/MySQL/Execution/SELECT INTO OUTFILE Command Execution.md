
| Prerequisites  |
| -------------- |
| FILE privilege |

---
# Check Privileges & Conditions
## FILE Privilege
Check if user has the FILE privilege.
## secure_file_priv
a global system variable [secure_file_priv](https://dev.mysql.com/doc/refman/5.7/en/server-system-variables.html#sysvar_secure_file_priv) limits the effect of data import and export operations, such as those performed by the `LOAD DATA` and `SELECT … INTO OUTFILE` statements and the [LOAD_FILE()](https://dev.mysql.com/doc/refman/5.7/en/string-functions.html#function_load-file) function. `secure_file_priv` may be set as follows:
- If empty, the variable has no effect, which is not a secure setting.
- If set to the name of a directory, the server limits import and export operations to work only with files in that directory. The directory must exist; the server does not create it.
- If set to NULL, the server disables import and export operations.

Check it with:
```shell-session
show variables like "secure_file_priv";
```

# Write To Processes stdin
Write to a processes stdin

# Write Web Shell
Write a webshell somewhere accessible in the webservers file system like a PHP or ASP webshell.

```shell-session
SELECT "<?...?>" INTO OUTFILE /location/on/server/file.php ; 
```