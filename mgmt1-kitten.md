This is the configuration for mgmt1 for group 3

The static IP will initially be set to 172.16.1.14

Hostname is mgmt1-kitten

### Network Configuration

1. Before turning the vm on, ensure to switch the network adapter from your WAN to your LAN

2. After turning on mgmt1, click on the small network and internet settings icon in the corner. Then once the settings menu pops up, click on change adapter options. Then click on Ethernet0, then click on properties, then click on Internet Protocol Version 4. From there we are going to set a static IP of 172.16.1.100, the subnet mask to 255.255.255.0 (/24), default gateway 172.16.1.2, and for now the DNS server to be 172.16.1.12 and the alternate to 172.16.1.13

![image](https://user-images.githubusercontent.com/90532149/235317439-1926f4bb-df72-4755-9116-d21efb096423.png)


