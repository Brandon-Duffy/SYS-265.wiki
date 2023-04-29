## Setting up AD on DC1
 - On DC1 
 - Open up powershell by typing “powershell” in the command line
 - Then run: Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
 - After this run Install-ADDSForest -DomainName kitten.local
 - On mgmt01 right-click on servers and select add new server and add DC1
 
## Setting up DC2 to be a domain controller

Invoke PowerShell and install Active Directory Services Role:

![image](https://user-images.githubusercontent.com/97912287/231806873-5caa29d5-c465-4e29-b958-f8652ebcf99f.png)

Set DC2's DNS as DC1's IP Address.

"Set-DNSClientServerAddress -InterfaceAlias <Ethernet> -ServerAddresses 172.16.1.12"

Once that's completed, promote the server to a domain controller in an existing domain. 

"Install-ADDSDomainController -InstallDns -Credential (Get-Credential kitten.local\Administrator) -DomainName kitten.local -SafeModeAdministratorPassword (ConvertTo-SecureString -AsPlainText <pw> -Force)

![image](https://user-images.githubusercontent.com/97912287/231808058-db6b4552-51f8-4a14-95be-0a18405e3d82.png)

Accept with [Y] Yes to continue

![image](https://user-images.githubusercontent.com/97912287/231808093-7e9ff41b-fcac-4f9e-a107-bc4f40b25600.png)

After restarting, run 'sconfig' and verify new DC is domain joined. 

On MGMT1 Server manager and add the new DC.

