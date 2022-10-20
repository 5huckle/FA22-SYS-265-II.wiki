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
- firewall-cmd --permanent --add-port=80/tcp # opens port for internet

## Ansible Playbook

### Setup

- go to galaxy.ansible.com, go to search tab, pick a suitable role (you can filter)

- use command line to download package onto linux box, look at the README on galaxy.ansible.com to see how the playbook should be set up

- playbooks go in /deployer/ansible/roles

- run ansible-playbook -i inventory.txt roles/main.yml # main.yml is the playbook being run, inventory.txt is the hostsfile, -i says read and parse hostfile

## Troubleshooting

### Problems

- DNS not resolving from controller outwards, but could receive dns input ie could be pung by hostname but could not ping by hostname
  - The fix had to do with adding my nameserver in resolv.conf, however he (Ali) added a new file to read from and I'm not entirely sure what 
    he did, but it works now

- Having a large issue with Win_Chocolately and ansible. It is not working and we cannot figure out why. Everything is correct on all of the systems and yet it still does not work. 

## Ansible Playbook

### Ansible Playbook Structure

<img width="431" alt="Screen Shot 2022-10-13 at 2 27 20 PM" src="https://user-images.githubusercontent.com/71235453/195677062-4863af09-893e-4ebc-b3f5-ce9846185ae1.png">
