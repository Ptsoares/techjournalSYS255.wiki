# Lab Summary 
The goal of this lab is to set up a file server and create file shares.
# Useful Commands and Instructions  
### Setting Up fs01-parker: 
Join the VM to the LAN by changing the network adapter in VMWare before starting the machine.  
Change the Admin password upon initial startup.  
Use `sconfig` after starting up the machine to change the hostname, network configuration, and join the parker.local domain  
 
Launch Server Manager on wks-02 and use "Install Roles and Features" to install the File and Storage Services if not already there- here is a link to explicit directions if necessary: [Installing File and Storage Services on Windows Server](https://www.server-world.info/en/note?os=Windows_Server_2019&p=smb&f=1)
 
Select "Manage", "Add Server", select the "DNS" tab, and enter the desired IP (In this case 10.0.5.10), which should return fs01 as a result if it was configured properly. Double click fs01 and then select "OK". FS01 should now be populated in the "Servers" list.  
 
In Windows Server Manager, select ad01 and select "Tools" then "Group Policy Management".   

# Problems and Troubleshooting  

# Tech Journal Questions 