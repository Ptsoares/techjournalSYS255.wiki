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
 
`ls -lrt` will list the most recently modified file at the bottom when listing (**List** files in **Reverse** order by **Timestamp** or **LRT**)
 
`chmod 600 ` + _filetype_ changes the mode to a stricter permission  
 
`touch threatIntell.bash` creates a new file called threatIntell  
 
`wget` + _URL_ will download the file from the URL location  
 
`sudo iptables -L -n` will list rules without resolving hostnames (in this case with the iptables ruleset used in the Week10 Classwork shown on the DNE-255 repository)  
 
`sudo iptables -F` will flush the file data (so it does not compound on itself when writing out the result) 
 
`top` is an interactive and live view of your current system- shows what applications are using the most memory and CPU (it is similar to task manager on Windows) 
 
"ctrl + c" will **kill** a running process  
 
"ctrl = z" **pauses** a process 
 
`jobs` will show the process (ex. "`top` is stopped") 
 
`%1` will bring the first process to the foreground (resuming it)
 
`%2` will bring the second process to the foreground (resuming it)
 
`fg` will bring the object to the foreground (ex. if you enter ctrl + z by accident to try and leave, except you've only put the nano file in the background, you haven't closed it) 
 
"alt + u" is undo 
 
"alt + e" is redo 
 
`cd /` brings you to the root of the system (equivalent to "C:\") 
 
Don't edit the boot file when a root user! 
 
`df -h` lists hard drive usage in a human readable format 
 
`ls etc/` lists out most configuration files 
 
Don't change the permissions on the etc/shadow file 
 
`ls proc/` is a sudo file system (shows process details) 
 
`which EXECUTABLE` shows you where the file is located (the path) (ex. `which ls` or `which ip`) (EXECUTABLE would be replaced with the applicable executable)
 
`ls tmp/` is the temporary directory which is deleted/cleared after reboot 
 
`su - USER` switches user (USER would be replaced with a valid username) 
 
`history !INDEX` will re-run the command at that index in the history (INDEX would be replaced with the corresponding number in history) 
 
some of the most important files on a linux device: `ls /etc/{passwd,group,hosts,resolv.conf,shadow}` (Note that /etc/shadow can only be edited by root) 
 
`scp -r /HOSTDIR/ USER@SYSTEM:~/REMOTEDIR` (Replace CAPS variables with their values) - Copy files to another directory
 
`file FILENAME` will give you information on the file, such as if it is a flat text file (Replace FILENAME with the file name)  
 
`tail /var/log/syslog` will open the system logs, which is useful for troubleshooting errors 
 
`service SERVICE restart` will restart the service, replacing the variable SERVICE with the appropriate service  
 
`cd ..` will navigate you back a directory