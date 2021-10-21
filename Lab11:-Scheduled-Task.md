# Lab Summary 
The goal of this lab is to create a scheduled task that runs the ping test script every five minutes- this will act as an alert system if any IPs go down.
# Useful Commands and Instructions 
"Windows Key" + "R" will provide a prompt to run a service- in this case for the lab, we want to run task scheduler ("taskschd.msc").  
 
In the pop-up window after naming and describing the task, it is important to select "run whether user is logged on or not", and select "Run with highest privileges"  
 
After configuring these settings, switch to the "Triggers" tab and select the "New" button in the lower left-hand corner. In the context of this lab I selected "On a schedule" for when to begin the task, then "One time", and made sure to select the "Repeat every:" box and then selected "5 minutes" and the duration of "Indefinitely". 
 
After completing the "Triggers" tab, select the "Actions" tab, where the scheduled event will run the PowerShell script. Select "New" and specify "PowerShell" as the program (PROVIDE THE FULL FILE PATH TO POWERSHELL), and then add the **file path** for where the script is (in this case the code requires that it be started using the desktop so that the .txt file can be created in that location and then later deleted, so you also need to specify the desktop as a file path for the "Start in" field).  
 
In order to start the task, you must provide credentials.  
 
Check services.msc on the desktop to ensure that task scheduler is running automatically.
 
Examine the "Conditions" and "Settings" tab for when it may be relevant (in this case, no changes need to be made).  

The Task Scheduler has an option to view history and logs, this can be used to ensure that the scheduled task is running and doing so correctly.
# Problems and Troubleshooting 
The major hiccup in this lab was ensuring that the full file path to PowerShell was provided under the "action" tab- the first time this did not have the full file path and thus resulted in errors in running the script. I was able to remedy this by conversing with a peer about how the system interprets file paths.
# Tech Journal Questions 
### What are your thoughts on this assignment?  
I felt that it was relatively simple to research and discover useful sources which outlined how to configure and establish a scheduled task, however some of the essential details were not explicitly available and required some testing to properly apply. The benefit of discussing an assignment with peers was apparent in this lab, especially since this lecture was virtual and there was not a professor nearby to confirm direction. Being forced to find information independently has helped make me feel more comfortable with configurations and administration tasks.
### Do you have any questions about scheduled tasks? 
Some of the options in the "conditions" tab were of interest to me- having situational usage for scheduled tasks is likely very helpful in some scenarios. How would working out of a VM affect these settings? (ex. AC power affects whether or not a task runs, do all VMs have a steady AC power supply technically?) Additionally, is there a sort of hierarchy for contradictory tasks, like what is found in the firewall?