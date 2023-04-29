## Setting up AD on DC1
 - On DC1 
 - Open up powershell by typing “powershell” in the command line
 - Then run: Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
 - After this run Install-ADDSForest -DomainName kitten.local
 - On mgmt01 right-click on servers and select add new server and add DC1
 
## Setting up DC2 to be a domain controller
 - Open up powershell by typing “powershell” in the command line
 - Then run: Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
 - After this run Add-Computer -DomainName kitten.local -Restart to join the domain
 - Head over to mgmt1 and add DC2 to be a server managed
 - Then promote it to a domain controller

