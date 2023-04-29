### Network Configuration 

1. First start off with switching the network adapter from you WAN to LAN in vcenter

2. After turning on mgmt2, edit the "/etc/netplan/00-installer-config.yaml" file with vi or nano and write it to look like this

![image](https://user-images.githubusercontent.com/90532149/235322998-bb0f581c-1e98-47df-8873-1a34b6d0dccb.png)

3. Then head into the "/etc/hostname" file with vi or nano and change the hostname to "mgmt2-kitten"

![image](https://user-images.githubusercontent.com/90532149/235323077-cb1c8b98-7f74-44c1-a96c-5a520dab8685.png)

4. After all that run `sudo netplan apply` to make the changes, you may have to restart the vm to get the hostname to change