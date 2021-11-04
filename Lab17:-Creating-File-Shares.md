# Lab Summary 
The goal of this lab is to set up a file server and create file shares so that users can access a viewable public drive and a personal, editable home drive.
# Useful Commands and Instructions  
### Setting Up fs01-parker: 
Join the VM to the LAN by changing the network adapter in VMWare before starting the machine.   

Change the Admin password upon initial startup.   

Use `sconfig` after starting up the machine to change the hostname, network configuration, and join the parker.local domain  
 
Launch Server Manager on wks-02 and use "Install Roles and Features" to install the File and Storage Services if not already there- here is a link to explicit directions if necessary: [Installing File and Storage Services on Windows Server](https://www.server-world.info/en/note?os=Windows_Server_2019&p=smb&f=1)
 
Select "Manage", "Add Server", select the "DNS" tab, and enter the desired IP (In this case 10.0.5.10), which should return fs01 as a result if it was configured properly. Double click fs01 and then select "OK". FS01 should now be populated in the "Servers" list.  
  
In order to set up the network drives and the file shares, a number of steps need to be completed. I will outline them below for both creating the P:/ (Public) drive and for the H:/ (Home) drive along with their file shares.

***

### Creating File Share for the Public Drive:  
Launch **Server Manager** and navigate to **File and Storage Services**, and then select the **Shares** tab.  
 
"Right Click" in the blank area under "fs01" and select **New Share**.  
 
This requires only a basic setup, and thus most of the setup wizard will involve setting the defaults. First, select **SMB Share**, then **Next**.  

Select the fs01 server, and check to see that the file path is to the C:/ drive, then select **Next**.   

Enter an appropriate name for the share (in this case I called mine "Public$"). Note the local path and remote path will repopulate. Remember the remote path, since this will be utilized shortly (consider copying it to your clipboard!). Select **Next** again.   

Leave the default permissions the way they are. Select **Next** as needed, and **Create** to finish and close the share.   
 
After the file share is created, "Right Click" the share, and select **Properties**.  
 
Select the **Permissions** tab and then click on **Customize Permissions**.  
 
Click the **Add** button. Click the link called **Select a Principal**.   
 
Here we are going to type in "Domain Users" and then choose **Check Names**.  
 
The entry should become underlined, meaning that it is valid. Once that happens, click **OK**.  
 
After doing this, make sure to select **Apply** to apply the changes in each window before closing it. This will ensure that the domain users have access to the public drive, however this is one of two areas where permissions are modified, with the other being in the GPO that affects our mapped drive.

***

### Creating File Share for the Home Drive: 
The process of creating the file share for the home drive is very similar, with a few key distinctions. In order for the drive to be uniquely accessible by each domain user, the file path will include a variable that points to `%LogonUser%`, so the drive will be mapped for the user when that user authenticates. In order to do this, we will need to create a file for each username on fs01. That will be done after the file share is set up and the permissions are adjusted, in addition to the Quota resource being installed. The variable name will come into play when the **Group Policy Objects** are created for each drive.
 
Proceed through the same setup process as with the public drive, however make sure to change the name (I used "Home$"). Make sure to change the permissions like how the public share was configured, only allow domain users to **Read/Execute** this file so that they can add, edit, and read.  
 
Return to the **Shares** page on Server Manager, and note the window on the right side of the screen with the title **Quota**.  
 
In order for users to add files and folders, etc. into their personal home drives, there needs to be storage allocation. Click on the link within the box that asks you to download the content to use that service.  
 
Follow the setup wizard (it's the add roles and features wizard used earlier), and then once that is added, check the **file path**, select the **checkbox**, and choose a reasonable **template** (I chose **2 GB**). Click **OK**.  
 
Now is a good time to set up the folders for _each user_ on the domain:  
 
From the **Shares** window in Server Manager, "Right Click" on the "Home$" share and select **Open Share**. This will open File Explorer for our fileserver, fs01. (This is how to do it on the GUI, however this can also be done by creating directories in the terminal on fs01 directly, but I find this to be easier).  
 
"Right Click" within the central whitespace, and navigate to **New** followed by **Folder**. This will populate a folder within the "Home$" share, and then name it in _exactly_ the same way as the username of a domain user.  
 
Repeat this process for the remaining applicable users.  
 
👍🏻 You've set up the file shares!! (Now time to work on the GPOs and Network Drives) 

***

### Create GPOs (Group Policy Objects) and configure settings for the network drives (Public):
In Server Manager, click on **Tools**, then select **Group Policy Management**. 

"Right Click" **parker.local** on the right side of the window with the server icon next to it. 
 
Choose **Create a GPO in this domain, and Link it here...** 
 
Name the GPO (I named this "Public Share Drive"). There is no "Source Starter GPO" to specify, simply select **OK**. 
 
"Right Click" the GPO and select **Edit**. This is how we are going to map the drive, and where that variable `%LogonUser%` comes into play for the H:/ drive. (However right now we are focused on setting up the P:/ drive, or Public drive. 
 
Navigate to **User Configuration** -> **Preferences** -> **Windows Settings** -> **Drive Maps**. "Right Click" **Drive Maps** and hover over **New**, then select **Mapped Drive**. 
 
The New Drive Properties page has two tabs, **General** and **Common**. The general tab will be where we specify the file path and the drive letter. The common tab will be the second location that we configure security. 
 
Begin with the **General** tab. In the "Location" field, the file path will be specified. It is important that this is exact to ensure that the information is accessible and populates. The entry in this case will be "**\\fs01-parker\Public$**". I labelled this as "Public Share". 
 
In the **Drive Letter** field, I selected the **Use:** button and under the dropdown menu I selected **P** for Public drive. 
 
Now, navigate to the **Common** tab. Check the box that says **Run in logged-on user's security context (user policy option)** if it is not already checked.  
 
Select **Apply** and then **OK**. Remember to do this in order to save the changes made.  

***

### Create GPOs (Group Policy Objects) and configure settings for the network drives (Home): 
Follow the same steps outlined for the Public drive outlined above, however use a contextually accurate name (Ex. Home$).  
 
Continue to follow the public drive setup instructions until you return to the **New Drive Properties** window. This is where the file path is specific and includes the `%LogonUser%` variable.  
 
The "Location" field is set to **\\fs01-parker\Home$\%LogonUser%**. Set the "Drive Letter" to **H** for Home$. 
 
Navigate to the **Common** tab at the top of the window. Select the same box as for the public drive, but in addition, select **Item-level targeting**. 
 
The "Targeting" button should become usable. Click on it.  
 
In the top left corner, select **New Item**, and choose **Security Group**. Enter "**Domain Users**" into the search area and select **Check Names**. The term should become underlined, and the  so select **OK**. 
 
Follow the same completion process of hitting **Apply** and then **OK** to apply/save changes while exiting the configuration windows. 
 
Open a PowerShell prompt and enter `gpupdate /force` to apply the group policy updates, and sign out of the account.  
 
Sign back in as a non-administrator and see if you can create a file or document in the P:/ drive.  
 
You shouldn't be able to- now go create a document or file in the H:/ drive.  
 
Sign onto another account- you shouldn't be able to see that item you just created on the other account, since it is under different ownership.

# Problems and Troubleshooting  
I faced great difficulty with regard to locating a suitable resource (or resources) on this topic- the most helpful resources provided how to navigate the pages, however they did not explain in-depth about how to adjust permissions or set up the GPO so that there are folders such as “Users”. This was something that the tutorials considered a critical step, however there was not any elaboration on how to approach setting them up. I discussed this lab initially with Max, and then later on I talked to Zach about setting up the network drives. He emphasized how to create the folders I kept reading about, and to install one other feature on the server manager which allocated storage space to the home drives. Once I did these things I was able to access all of the drives with the proper permissions set for each user.

# Tech Journal Questions 
### What resources did you use to complete it? 
 
I used [seagate](https://www.seagate.com/support/kb/business-storage-windows-server-nas-how-to-create-a-shared-folder-005868en/)’s and [activedirectorypro](https://activedirectorypro.com/map-network-drives-with-group-policy/)’s tutorials on creating a file share and mapping network drives, respectively.
### What additional questions do you have about file servers? 

Where on the internet can I locate reliable and detailed information regarding setup and maintenance of file shares and their corresponding network drives? If I cannot locate a reliable or detailed source, where else/who else should I look/refer to?
