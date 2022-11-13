## Setup

### DFS1 + DFS2

After resetting the admin password as required at every initial login, I used sconfig to configure the network and computer name. I made the computer names DFS1-jibreel and DFS2-jibreel before adding them to the domain. I made the DNS servers 10.0.5.10. 

I followed the same steps for both computers however for DFS2 I encountered random issues with accessibility. Restarting the server fixed the issue. 


### File Server Role

Step 1: On MGMT01, go to Server Manager > (right click) All Servers > Add Servers. Look up 'dfs' and add both DFS computers as a server

Step 2: Up on top, click Manage > Add Roles and Features. Go through the wizard, add the File Server Role to DFS 1 and 2 if they are not already installed. You may also need to add RSAT (Remote Server Administration Tools) >  Role Administration Tools




