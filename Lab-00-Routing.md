## Setup

Basic set up includes DNS, Hostnames, IP addresses, Gateways, DHCP/No, Domains, and DNS servers. I say DNS twice because DNS is always an issue.

sconfig us a useful tool for setting up Windows Boxes

ALWAYS RENAME SERVER BEFORE INSTALLATION

### OS Configuration

Configure pfSense similarly as you did during SYS255.  If you run into trouble, here's the link to the [SYS255 Lab that covers pfSense](https://drive.google.com/open?id=1a-Kwc611NmL5LO5RuOpHpx0TWYslicZX).  A couple pointers:
It will take a minute or so for a timeout to occur when configuring interfaces.  It is waiting for a dhcp server that just does not exist.
 * We are not using VLANs
 * VMX0/em0 and VMX1/em1 are WAN and LAN respectively
 * Your WAN interface will be set to your assigned IP, while the LAN IP will be set to 10.0.5.2/24
 * Your WAN upstream gateway address is 10.0.17.2
 * We are not using IPv6 on WAN nor LAN
 * We are not using the firewall for DHCP on the LAN
 * Do not revert to http

When you are done, your console should look like this 

<img width="624" alt="Screen Shot 2022-11-03 at 2 20 18 PM" src="https://user-images.githubusercontent.com/71235453/199803288-d4583d1f-4c2e-4202-9720-7bd15b750104.png">




## Creating a New Local Account

[Here](https://docs.google.com/document/d/1mnjUIZ1UqK6Klw2ZKlOs8Gf7nMETFqud6lb-eIyD2HE/edit)

## Troubleshooting

### Issues

The only issues I had with this lab involved looking up reverse records on DNS using powershell. I would attempt to use the same command for revealing A records, which was ultimately the issue. I had to adjust the command to look up reverse records rather than records.
