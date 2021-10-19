# Lab Summary 

# Useful Commands and Instructions 

# Problems and Troubleshooting 

# Tech Journal Questions 


Review the security event log 


Directory to save files: 

$myDir = "C:\Users\parker.soares-adm\Desktop\" 


List all the available Windows Event Logs 

Get-EventLog -list 


Create a prompt to allow user to select the Log to view 

$readLog = Read-host -Prompt "Please select a log to review from the list above" 


Print the results for the log 

Get-EventLog -LogName $readLog -Newest 40 | where {$_.Message -ilike "*new process has been*"} |export-csv -NoTypeInformation `
-Path "$myDir\securitylogs.csv"