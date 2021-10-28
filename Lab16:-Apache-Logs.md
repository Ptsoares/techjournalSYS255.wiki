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
| Field Name | Ex. Success Value |
| :--------: | :---------------: |
| Client IP Address | 10.0.5.150 |
| RFC 1413 Identity (Apache doesn’t attempt to determine unless IdentityCheck is set to <On> | - |
| Userid (Will not be specified if doc isn’t passwd protected) | - |
| Request Timestamp | [28/Oct/2021:11:24:37 -0400] |
| Client Request Line | “GET / HTTP/1.1” |
| Status Code (Successful ones begin with 2, redirects with 3, client errors with 4, and server errors with 5) | 304 |
| Size of Object (Returned to client) | - |
| “Referer” HTTP Request Header (The site the client reports having been referred from) | "-" |
| User-Agent HTTP Request Header (ID Info client browser reports about itself) | “Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/94.0.4606.81 Safari/537.36” |


**Complete list of status codes can be found in the HTTP Specification (RFC2616 section 10)** 
 
| Field Name | Ex. Failure Value |
| :--------: | :---------------: |
| Client IP Address | 10.0.5.150 |
| RFC 1413 Identity (Apache doesn’t attempt to determine unless IdentityCheck is set to <On> | - |
| Userid (Will not be specified if doc isn’t passwd protected) | - |
| Request Timestamp | [28/Oct/2021:11:24:34 -0400] |
| Client Request Line | “GET /doesnotexist.html HTTP/1.1” |
| Status Code (Successful ones begin with 2, redirects with 3, client errors with 4, and server errors with 5) | 404 |
| Size of Object (Returned to client) | 215 |
| “Referer” HTTP Request Header (The site the client reports having been referred from) | "-" |
| User-Agent HTTP Request Header (ID Info client browser reports about itself) | “Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/94.0.4606.81 Safari/537.36” |