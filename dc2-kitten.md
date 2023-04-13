Domain Controller 2 is connected to Domain controller 1. 
![image](https://user-images.githubusercontent.com/97912287/231805480-6d9a44b4-6538-4ef0-ae4d-1adc3c3bc357.png)


How to create a redundant ADDS: 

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


