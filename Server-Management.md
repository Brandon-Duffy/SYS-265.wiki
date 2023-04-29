Make sure to install the following services onto mgmt1 for remote mangagement:
 - Remote Server Administration Tools
 - AD DS and AD LDS Tools
 - DHCP Server Tools
 - DNS Server Tools
 - File Services Tools

## Adding DC1, DC2, DFS1, and DFS2

1. On mgmt1 open up `Server Manager`

2. Then click on `Manage` then `Add Servers`

![image](https://user-images.githubusercontent.com/90532149/235318692-3524619e-e22d-4f12-aa68-b7edadf18456.png)

3. If you are in the active directory section, enter the hostname of the host your are adding and click `Find Now` but if you are in the DNS section you must enter the IP address

![image](https://user-images.githubusercontent.com/90532149/235319046-ffe972a5-ccf5-40ae-bd55-1f45f2efb9a4.png)

![image](https://user-images.githubusercontent.com/90532149/235319072-3df38bfa-7a64-4ae2-8fb0-b48f52e7d61a.png)

Repeat this until you have added all of the servers that you will be managing


