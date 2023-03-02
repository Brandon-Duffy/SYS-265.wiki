Configuring Controller, Ansible1, and Ansible2.

Create sudo users on Controller(Ubuntu):
sudo adduser deployer
sudo adduser deployer sudo

IP of Controller = 10.0.5.90/24

Create sudo deployer user on Ansible1(CentOS) and Ansible2(Rocky)
sudo adduser deployer
sudo passwd deployer
sudo usermod -aG wheel deployer

Change IPs with NMTUI on Ansible 1 and 2, then 'systemctl restart NetworkManager'

Once everything talks to each other, create an RSA keypair with passphrase protected private key.
As deployer on Controller:
ssh-keygen -t rsa
PF SYS265





