(Write a tool that extracts from wireshark traffic dnsnames to ips  to mac addresses and whether they use unencrypted protocols and any secrets captured)
# Start Sniffing
Start all network sniffing tools that will be used. Depending on your situation here are some:
- WireShark
- `pktmon.exe`
- Start net-creds 
- NetMiner
- `sudo responder -I ens224 -A`
# Host Enumeration
map dns names -> ips -> mac addresses or just ips -> mac addresses or just ips or just mac addresses.
# Traffic Of Interested
In the created index of hosts, mark which ones were using protocols of interest:
## Pwnable
In the created index of hosts, mark which ones were using interesting protocols with known exploits. Do it by first filtering for the following and then combing the traffic to make sure none were left out:
- LLMNR
- MDNS
- NBT-NS
- SMB
- WINRM
- LDAP
- FTPS
- SSH
- HTTPS
- Kerberos
- SNMPv3
## Unencrypted 
In the created index of hosts, mark which ones were using unencrypted protocols and which unencrypted protocols they were using:
- FTP
- Telnet
- Rsync
- HTTP
- IPMI
- SNMPv2
- SNMPv1
# Credentials
Use your tool you created on the WireShark file to look for secrets / credentials. If you havent made the tool comb manually. This can be done by filtering for the unencrypted protocols used and looking through the traffic.
Inspect the output of net-creds and NetMiner.
