# Lab Summary 
The goal of this lab is to use scripts to create a custom GPO (in the event that the GPO editor doesn't have the desired object)
# Useful Commands and Instructions 
* Installation of RSAT's group policy management tool through the cmd line: `DISM.exe /Online /add-capability /CapabilityName:Rsat.GroupPolicy.Management.Tools~~~~0.0.1.0` (This can also be done through the GUI)
* Code used in "lastLogin.bat" file:   

Get the userprofile environment variable  

`$user = $ENV:USERPROFILE  `

Get Current date and time  

`$theTime = Get-Date ` 

Write a message with the time to a file as a string.  

`echo “You logged in at: $theTime” | Out-File -Encoding ASCII -Append -FilePath “$user\Desktop\Login-time.txt”`
* The environment variables are used by Windows to find the path to well-known locations.  `$ENV:USERPROFILE`  defaults to
C:\Users\<username>
where <username> is the user that authenticated.
* Out-File is a cmdlet to write results as a string to a regular file.  -Append is used so that when Out-File is invoked, it will open the file and jump to the bottom of it and then write the results.
* `cmd  /c  start  %windir%\System32\WindowsPowershell\v1.0\powershell.exe -windowstyle hidden -ExecutionPolicy Bypass -file “%~dp0LastLogon.ps1”` is the script to run the "LastLogon" file (a copy of the lastLogin.bat file shown above with the .ps1 file extention). This script starts PowerShell and bypasses the default Windows security policy to allow the script to run and execute the .ps1 file.
# Problems and Troubleshooting 
One of the major troubleshooting processes in this lab involved keeping files organized and focusing on the syntax of the files- doublechecking path names and correcting potential spelling issues was crucial to being successful, and through discussion with peers we ensured that we used the correct accounts for testing (the accounts inside of the specified group, in this case I used the user "Alice" who was under the "custom-desktop" group where the custom GPO was applied. 
# Tech Journal Questions 
Include your code for the two scripts in your journal entry (DONE).