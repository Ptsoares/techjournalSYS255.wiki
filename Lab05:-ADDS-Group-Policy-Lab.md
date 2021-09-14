# Lab Summary 
The goal of this lab is to create an OU (organizational unit) in the parker.local domain, a **group policy**, and apply settings to various computers in the newly created OU.
# Useful Commands and Instructions 
* Right-Clicking options with the "Active Directory Users and Computers" window often provides the additional options necessary to complete a task- it acts as a shortcut to various properties available to the user.
* Things such as computers can be "clicked and dragged" to new locations (however beware the potential consequences given the permissions hierarchy!!)
* The "properties" tab is one of the best places to look when unsure of where something is
* "Group Policy Management" is located under the "Tools" tab in the Server Manager on ad01
* **Relationship between the OU's created in Active Directory and the Policy hierarchy shown in the Group Policy Management window: The big takeaway is that the group policy window does not show the contents of an OU like accounts and computers but allows you to apply policy to them**
* Group Policy Object can be shortened to GPO
* Select "Apply" before "OK"
* `gpresult /r` is a useful command which shows user settings and RSOP data (RSOP stands for Resultant Set of Policy). The RSOP data shows the user a report of group policy settings. [Reference](https://searchwindowsserver.techtarget.com/definition/RSoP-Resultant-Set-of-Policy) 
* `gpupdate /force` followed by `gpresult /scope computer /r` forces group updates and then displays RSOP data and computer settings
# Problems and Troubleshooting 
In order to navigate through the database to retrieve policies, I relied on the hierarchy provided in the screenshots within the lab instructions- now that the process has been repeated a few times, there is a better understanding of where/how to locate policies through the GPO Management Editor. In order to run the `gpresult` command, I had to relaunch PowerShell as an administrative user, despite being logged on as the administrator.
# Tech Journal Questions 
## Create a detailed plan of how to prepare for next week’s assessment where your network will be destroyed and you have to rebuild.  For example, what documents will you use? Who will you contact for assistance? What additional information or resources do you need from me to prepare for the assignment?
My plan for the rebuild assignment is to utilize the document record of all the labs that have been worked on so far, and reference information from there. I have a filing system on my drive which has all of the completed labs in addition to the responses I've submitted, and some troubleshooting records. I also plan on utilizing my tech journal for reference, especially on the spots that held me up the first time around. I am aware of and plan to utilize the email system in place for this class if necessary as well. I plan to get a large portion of the work done on Sunday, and bring questions or issues up to peers and/or the professor on Monday as needed. I am making sure to save my scripts as notes on my google drive before the wipe so that I retain practice information as well.