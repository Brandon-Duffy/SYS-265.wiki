Administrator
ropebucket1!

IP - 172.16.1.20
Default Gateway - 172.16.1.2
DNS - 172.16.1.12
Alt DNS - 172.16.1.13

- Use 'sconfig' to enter the configuration interface and select '8' to change network settings. 
- Select a Static IP, ours is 172.16.7.20, Netmask of 255.255.255.0, Preferred DNS Server to 172.16.1.12, Alternate DNS server to 172.16.1.13.

# Connect DFS to the Domain
- on 'sconfig', select option '1' to connect to our domain. When asked to join the domain, enter kitten.local with an authorized domain/user. 

- Change hostname with option '2' to something easy, 'dfs1-kitten'. 

Once completed, restart the server.

To check if changes were successful:
- run 'ipconfig /all' to see if the static IP is the same
- run 'sconfig' to verify you are connected to the Domain and the hostname has changed. You should now have connectivity with the domain. 