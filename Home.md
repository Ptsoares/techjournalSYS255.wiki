Welcome to the techjournalSYS255 wiki!


Helpful Notes (Separate from lab work, mostly in class lecture and scripting work):

### LINUX (CentOS): 
 
`grep -v '^#' /etc/postfix/main.cf |grep '.'` filters out commented lines and spaces in the config file, making it easier to see applied changes and lines that the system doesn't ignore in the file. 
 
`egrep -i 'pop3|imap'` searches for multiple keywords in a case-insensitive manner ("pop3" and "imap" would be replaced with other search terms as needed)

`netstat -an` shows all connected network sockets (all open ports) (-n means don't resolve hostnames, -a means show all)

`ps -ef` lists all running processes 

`lsof -i -n`lists the following: user running process, process ID, length running, process name

`firewall-cmd --help` is a useful command to understand how to use the firewall through the terminal

receiving mail history: `tail /var/log/maillog`
 
### WINDOWS:  
 
### LINUX (xUbuntu):

`sudo apt update` will download metadata of available packages in the Ubuntu repository  

`sudo apt upgrade` upgrades all available packages  
 
`mkdir .ssh` will make a directory within the current directory called ".ssh"  
 
`ip a` is the Linux equivalent of Windows' `ipconfig /all` 
 
`ls -lrt` will list the most recently modified file at the bottom when listing
 
`chmod 600 ` + _filetype_ changes the mode to a stricter permission  
 
`touch threatIntell.bash` creates a new file called threatIntell  
 
`wget` + _URL_ will download the file from the URL location  
 
`sudo iptables -L -n` will list rules without resolving hostnames (in this case with the iptables ruleset used in the Week10 Classwork shown on the DNE-255 repository)  
 
`sudo iptables -F` will flush the file data (so it does not compound on itself when writing out the result)