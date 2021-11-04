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
  
**Lab Incomplete- not all instructions provided**
# Problems and Troubleshooting  
I faced great difficulty with regard to locating a suitable resource (or resources) on this topic- the most helpful resources provided how to navigate the pages, however they did not explain in-depth about how to adjust permissions or set up the GPO so that there are folders such as “Users”. This was something that the tutorials considered a critical step, however there was not any elaboration on how to approach setting them up. As a result, I was able to set up my network configuration, and I at least managed to make a viewable P:\ drive. I haven’t yet gotten to a point where I feel comfortable with this content yet unfortunately.

# Tech Journal Questions 
### What resources did you use to complete it? 
 
I used [seagate](https://www.seagate.com/support/kb/business-storage-windows-server-nas-how-to-create-a-shared-folder-005868en/)’s and [activedirectorypro](https://activedirectorypro.com/map-network-drives-with-group-policy/)’s tutorials on creating a file share and mapping network drives, respectively.
### What additional questions do you have about file servers? 

Where on the internet can I locate reliable and detailed information regarding setup and maintenance of file shares and their corresponding network drives? If I cannot locate a reliable or detailed source, where else/who else should I look/refer to?
