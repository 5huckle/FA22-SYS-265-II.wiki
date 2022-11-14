## Setup

### DFS1 + DFS2

After resetting the admin password as required at every initial login, I used sconfig to configure the network and computer name. I made the computer names DFS1-jibreel and DFS2-jibreel before adding them to the domain. I made the DNS servers 10.0.5.10. 

I followed the same steps for both computers however for DFS2 I encountered random issues with accessibility. Restarting the server fixed the issue. 


### File Server Role

Step 1: On MGMT01, go to Server Manager > (right click) All Servers > Add Servers. Look up 'dfs' and add both DFS computers as a server

Step 2: Up on top, click Manage > Add Roles and Features. Go through the wizard, add the File Server Role to DFS 1 and 2 if they are not already installed. You may also need to add RSAT (Remote Server Administration Tools) >  Role Administration Tools

Step 3: Install DFS Management tools and roles on MGMT. Install DFS namespace and replication on MGMT as well as DFS replication on both DFS servers


![image](https://user-images.githubusercontent.com/71235453/201553737-7dd9cd87-1bdb-4302-9a56-171fc8ad2aec.png)


### DFS Namespace

Create a new DFS Namespace on MGMT01, making it a namespace server.

Name the namespace “dfsshare”, editing the share permissions to allow all users read & write to a local path of C:\DFSRoots\dfshare for a domain-based namespace. See screenshot below.

![image](https://user-images.githubusercontent.com/71235453/201554591-74329bcc-981d-46ef-b3aa-87a5ec493fd7.png)


***
### Troubleshooting:

If you run into this issue:

![image](https://user-images.githubusercontent.com/71235453/201551707-80f9bc92-7d82-410c-821c-aa9ac42f1109.png)

It is likely because you did not install the proper roles



