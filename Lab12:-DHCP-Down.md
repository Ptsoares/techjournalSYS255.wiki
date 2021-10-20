# Lab Summary 
The goal of this lab is to install and configure DHCP through Windows (as opposed to Linux)
# Useful Commands and Instructions 
Under the **manage** tab in Server Manager, select the option to **add roles and features**  
Select the "Role Based or Feature Based" option, click "Next, then  and then select the appropriate server (In my case, AD02)  
On the next screen, there is the option to select roles. Check the box labelled **DHCP Server**  
Select the install button, and wait for the process to complete.  
Under the notification button (flag), there is a notification with a link to "Complete DHCP configuration"- select this.  
Within the configuration there are options to input the IPs for the default gateway and DNS servers. Make sure you enter this information.  
After configuration, the server needs to be joined to the domain, so ensure that you authorize with Admin credentials to do so.  
There will then be a summary page which will show the last steps being completed. Once this is finished you may close the window. 

# Problems and Troubleshooting 
I looked at my server manager and saw that there was an option to install a DHCP server through this service, and that means that the server would be accessible through the Windows GUI. I researched how to install and configure the DHCP server, and double-checked the questions asked within the lab to ensure that I configured the server correctly and connected it to the parker.local domain. After completing the installation and configuration, the hardest part of the lab in terms of troubleshooting was setting up the Scheduled task and finding all three locations to verify successful implementation of the script. The first time around I failed to realize the need for a full file path pointing to PowerShell, and after having a conversation with Max about how the system accesses PowerShell, I was able to remedy the issue and confirm that the scheduled task was working as planned. With regard to looking at the email, I was having issues finding and configuring the Thunderbird email client, so I resorted to accessing the email through the mail server to ensure that the message was sent with the host-down.txt attachment.
# Tech Journal Questions
See Troubleshooting