## Controller setup

### Network setup

- edit /etc/netplan/00-installer-config.yaml
  - network: ethernets: ens160: dhcp4: no addresses: [192.168.100.120/24] gateway4: 192.168.100.1 nameservers: addresses: [8.8.8.8, 1.1.1.1]          version: 2
- change hostname 
  - sudo hostnamectl set-hostname whatever-jibreel

### Account information

- adduser jibreel
- username:deployer password:Deployer1 privilege:root
- 
