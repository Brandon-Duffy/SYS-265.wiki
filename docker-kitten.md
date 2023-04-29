### Network Configuration 

1. First start off with switching the network adapter from you WAN to LAN in vcenter

2. After turning on docker, edit the "/etc/netplan/00-installer-config.yaml" file with vi or nano and write it to look like this

![image](https://user-images.githubusercontent.com/90532149/235324571-6ab8bb42-3737-4f50-901d-ff1097835622.png)

3. Then head into the "/etc/hostname" file with vi or nano and change the hostname to "docker-kitten"

![image](https://user-images.githubusercontent.com/90532149/235324596-40636dc8-1ccd-4ba8-87ed-521f0e37d667.png)

4. After all that run `sudo netplan apply` to make the changes, you may have to restart the vm to get the hostname to change
