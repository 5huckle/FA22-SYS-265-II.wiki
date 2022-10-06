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

### ssh-keygen

- ssh-keygen
- ssh-copy-id -i ~/.ssh/id_rsa.pub deployer@ansible1-jibreel
- ssh-copy-id -i ~/.ssh/id_rsa.pub deployer@ansible2-jibreel

## Ansible (both)

### Hostname and Network 

- Hostname and Network set up done through nmtui

## Troubleshooting

### Problems

- DNS not resolving from controller outwards, but could receive dns input ie could be pung by hostname but could not ping by hostname
  - The fix had to do with adding my nameserver in resolv.conf, however he (Ali) added a new file to read from and I'm not entirely sure what 
    he did, but it works now
