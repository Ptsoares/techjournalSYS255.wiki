# Lab Summary 
The goal of this lab is to learn how to interpret Apache Logs and understand their format.
# Useful Commands and Instructions 
(Note that this setup is through a virtual host and not through the usual directory shown in class, refer to the Apache setup tutorial) 

`sudo -i` to access root privileges (cannot enter log directory as basic user) 

`cd /var/www/parker.local/log` will change directory to logs- when you `ls` this directory you can view the various log types. 

In the context of this log, we are viewing requests.log as opposed to error.log: `tail requests.log` will show the site requests.
# Problems and Troubleshooting 
When attempting to locate the Apache logs in the Mail01 server, I could not locate them initially- they were not located in the same directory as my peers because I set up my web server differently. By looking in the config file and listing out the directories as I searched, it showed that the logs were in `/var/www/parker.local/log` under the directory called `requests.log`.
# Tech Journal Questions 
Here are two tables that outline the various fields and what they look like when successful vs. unsuccessful:
