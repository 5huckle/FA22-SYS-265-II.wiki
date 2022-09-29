# SETUP

## Setting up CentOS 7

### Steps

* elevate to root

* add privileged user, switch to that account

* change hostname, ip address, gateway, dns, search domains, -- nmtui is a useful tool

* disable root ssh # vi /etc/ssh/sshd_config, look for PermitRootLogin, remove # and change value to no

* if desired, manage remotely via ssh