## Network Management Lab

In this lab, we are going to configure SNMP services on fw01, web01 and ad01.  We are going to configure a network monitoring system called nmon01, where we will query our systems for SNMP properties.




## How to

### Install snmp on ad01

Add server to 'All Servers' on MGMT01, make sure you have Domain Admin credential access and that ad01 is joined to your domain

Select ad01, go to 'add roles and features'

Make sure the server pool you are selecting is ad01

snmp is a feature, not a role

Should look something like this

<img width="346" alt="Screen Shot 2022-11-03 at 3 21 11 PM" src="https://user-images.githubusercontent.com/71235453/199815075-b9201a71-56fb-406c-862f-888333a3045a.png">

Once this has finished installing, you will be able to remotely access and control ad01 without SSH

### Open ports on windows commandline (Note: This is not necessary for this lab, but I am leaving it in because it may be useful another time)

> netsh advfirewall firewall add rule name="ALLOW SSH" dir=in action=allow protocol=TCP localport=80

Check to see if the rule was created

> netsh advfirewall firewall show rule name="ALLOW SSH"

