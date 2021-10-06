# Lab Summary 
The goal of this lab is to set up the mail server (which uses CentOS 7 Linux).
# Useful Commands and Instructions 
`ps -ef` lists **all running processes** in Linux.   

`lsof -i -n` Lists open files (lsof) with open sockets (-i), without resolving hostnames (-n). 
 
`grep smtp /etc/services` lists common protocols and ports- (after using the command above, this shows the user that SMTP uses port 25, since it is not shown using the previous command) it is important to note that in this case SMTP was specified in the command, however that is interchangeable.  

`less /etc/postfix/main.cf` displays the postfix config file   

"search term" + **site:** + url of a site will search the site for the search term within Google. (ex. "Apache site:wiki.centos.org")   

While using nano, <ctrl+v> is the navigation key for "page down" 
 
`ps aux | grep -i` followed by a keyword will list running processes with the keyword. 

### Record of setup and config for postfix:  
As a root user: `yum install postfix dovecot` (In this case postfix was already installed) followed by `yum remove sendmail` (which was not on the system in this case).  
 
Editing "/etc/postfix/main.cf" as the config file for postfix: (need to cd into the directory before using vi or nano to edit) 
 
`myhostname = mail01.parker.local` 

`mydomain = parker.local` 

`myorigin = $mydomain` 

`inet_interfaces = all` 

`mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain` 

`mynetworks = 10.0.5.0/24, 127.0.0.0/8` 

`home_mailbox = Maildir/` 

Source: [Reference](https://wiki.centos.org/HowTos/postfix)

### Record of setup and config for dovecot:  
 
Dovecot was already installed during the previous step, however if needed the command to install it alone is `yum install dovecot` 
 
The config file is edited by entering `sudo nano /etc/dovecot/dovecot.conf` 
 
Once editing the config file, I edited/uncommented the file to include the following: 
 
1: `protocols = imap imaps pop3 pop3s` (Note: Omit `imaps` and `pop3s` in the future)

2: `mail_location = maildir:~/Maildir` 

3: `pop3_uidl_format = %08Xu%08Xv` 

4: `# Required on x86_64 kernels` 

5: `login_process_size = 64`  (Note: Do not include in the future) 
 
### Record of commands used to find port numbers for POP3 and IMAP: 
 
`grep pop3 /etc/services` and `grep imap /etc/services` shows the port numbers for the given protocols. 
 
POP3 uses ports 110 and 995 according to the command. 
 
IMAP uses ports 143, 220, and 993. 
 
### Record of command used to show IMAP and POP3 ports are open (following installation): 
 
`lsof -i -n` returned multiple instances of POP3 and IMAP, demonstrating that the ports are open.

### Resource Used to Create a MX record on Windows Server 2019: 
 
[Reference](https://www.mustbegeek.com/add-mx-record-in-windows-dns-server/) 
 
### Record of process used to ensure that MX record was setup properly: 
 
(On wks01 or wks02) `nslookup`, `set q=mx`, Prompt: "parker.local" isolates and provides the MX record through the prompt. 
 
### Record of the command used to view the running postfix process: 
 
`ps aux | grep -i postfix` returns processes with the term "postfix" present.

# Problems and Troubleshooting 
After editing the dovecot config file I needed to start the service- I couldn't find lines including some of the commands for the config file (2-5) so I added them at the bottom of the file and then tried running the commands in the resource mentioned above. "Command not found" was the result, so I figured the version was likely outdated and I tried what I knew to troubleshoot- I ran: `systemctl enable dovecot`, `systemctl start dovecot`, and `systemctl status dovecot -l` to start the service and check if it was running correctly. `systemctl status dovecot -l` demonstrated to me that "imaps" and "pop3s" are outdated and should be removed. In addition to this, `login_process_size` was also an outdated setting, and that also needed to be removed. I entered back into the config file, made the necessary edits, and then used `systemctl restart dovecot` to update my changes.
# Tech Journal Questions 
### What problems did you encounter in this lab? 
See "Problems and Troubleshooting".
### What questions do you have regarding SMTP, email, or this lab? 
When I was setting up the MX record, I looked at the first entry field about child and parent domains, is this what the student accounts for champlain use? My email uses @**mymail**.champlain.edu, so is “mymail” an example of when you’d input something there?
### What did you like the most and the least about this lab? 
It was a little intimidating at first to navigate through a large amount of information with minimized guidance, and as a result it took much longer than usual to document my work effectively, since in the past I would save labs to my drive so that they could be used as future references. On the flip side of this, being put into a situation where I needed to be more independent, I was proud of myself when I was able to recall commands to try when the online resource did not work as planned- it showed me that I am indeed learning and internalizing how Linux works.