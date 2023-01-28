This lab required us to login as our named domain admin and change our network setting to DHCP. I went to PfSense (10.0.5.2) and went through the UI to enable DHCP on our firewall. It was quite simple to configure through its GUI.

Changes: Enabled DHCP through our LAN

Set an IP Scope range of 150-175.

Input our DNS server of 10.0.5.2

And at the end, HIT SAVE. I did not hit the correct save button and died inside for half an hour. I had to go on MGMT box and have 10.0.5.2 be a trusted website on Internet explorer. 

The final step was to go on AD01 and go into sconfig and simply enable DHCP on the network settings option. 