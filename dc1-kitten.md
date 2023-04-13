Configuration for dc1 for group 3 is as follows
IP - 


1. When you turn on dc1 you will be prompted to change the administrator password, do so and don't forget it!

2. Type the command _sconfig_ which will take you to where we will do most of the configurations

![image](https://user-images.githubusercontent.com/90532149/231520784-44870014-633d-496b-8830-886ce9bba96b.png)

3. Make sure windows updates are manual then select option 8 for network settings

From there enter 1 to change the adapter options for only option shown

![image](https://user-images.githubusercontent.com/90532149/231521124-adf51cd3-db57-4ab1-93b6-8a6d4c33fe8f.png)

4. Enter option 1 to set the addresses

* DC1 IP - 172.16.1.12
* Subnet - Default
* Default Gateway - 172.16.1.2
* DNS - 127.0.0.1
* Alt DNS - 172.16.1.13

Invoke PShell 
‘Install-WindowsFeature AD-Domain-Services -IncludeManagementTools’
‘Install-ADDSForest -DomainName kitten.local’

Hit Y when prompted to make these servers Domain Controllers. 

