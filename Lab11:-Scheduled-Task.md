# Lab Summary 
The goal of this lab is to create a scheduled task that runs the ping test script every five minutes- this will act as an alert system if any IPs go down.
# Useful Commands and Instructions 
"Windows Key" + "R" will provide a prompt to run a service- in this case for the lab, we want to run task scheduler ("taskschd.msc").  
 
In the pop-up window after naming and describing the task, it is important to select "run whether user is logged on or not", and select "Run with highest privileges"  
 
After configuring these settings, switch to the "Triggers" tab and select the "New" button in the lower left-hand corner. In the context of this lab I selected "On a schedule" for when to begin the task, then "One time", and made sure to select the "Repeat every:" box and then selected "5 minutes" and the duration of "Indefinitely". 
 
After completing the "Triggers" tab, select the "Actions" tab, where the scheduled event will run the PowerShell script. Select "New" and specify "PowerShell" as the program, and then add the **file path** for where the script is (in this case the code requires that it be started using the desktop so that the .txt file can be created in that location and then later deleted, so you also need to specify the desktop as a file path for the "Start in" field).  
 
In order to start the task, you must provide credentials.  
 
Check services.msc on the desktop to ensure that task scheduler is running automatically.
 
Examine the "Conditions" and "Settings" tab for when it may be relevant (in this case, no changes need to be made).
# Problems and Troubleshooting 

# Tech Journal Questions 
### What are your thoughts on this assignment?  

### Do you have any questions about scheduled tasks? 
