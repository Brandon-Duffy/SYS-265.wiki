This is the configuration for mgmt1 for group 3

The static IP will initially be set to 172.16.1.14

Hostname is mgmt1-kitten

### Network Configuration

1. Before turning the vm on, ensure to switch the network adapter from your WAN to your LAN

2. After turning on mgmt1, click on the small network and internet settings icon in the corner. Then once the settings menu pops up, click on change adapter options. Then click on Ethernet0, then click on properties, then click on Internet Protocol Version 4. From there we are going to set a static IP of 172.16.1.100, the subnet mask to 255.255.255.0 (/24), default gateway 172.16.1.2, and for now the DNS server to be 172.16.1.12 and the alternate to 172.16.1.13

### Adding dc1, dc2, dfs1, and dfs2 to be managed through mgmt1 with gui

1. Open up server manager on mgmt1 

![image](https://user-images.githubusercontent.com/90532149/235220452-cb8086bc-c1bb-4d6f-8a3f-9ec209520822.png)

2. Click on the "manage" option and select add servers which will open up this menu

![image](https://user-images.githubusercontent.com/90532149/235220696-1a8945f0-f782-4a49-b0ae-8669f70a69b5.png)

3. Click on the name section and type in the name of each server to add them

After adding the servers there head back to the main menu and select "all servers" where each server you have added will be displayed

![image](https://user-images.githubusercontent.com/90532149/235221711-d8a055d6-f391-46d7-8b42-08aba599866a.png)


