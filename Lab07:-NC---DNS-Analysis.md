# Lab Summary 
The goal of this lab was to look further into how DNS works by examining packet captures in WireShark after pinging various IPs.
# Useful Commands and Instructions 
Once again, using filters in WireShark is beneficial to the user- once again, "udp.port == 53" was used to filter out DNS protocol specifically.
# Problems and Troubleshooting 
It is vital to utilize the dropdown arrows within WireShark in order to find certain information which is nested underneath other layers of data. In order to locate information such as "Authoritative Nameservers", you need to look under "Domain Name Systems" first.
# Tech Journal Questions
## What are some DNS records?
HINFO means “host information”  

* Provides the CPU type and OS information- this is used by application protocols. 

MX means “mail exchange” 
* This is how email is directed to a mail server (therefore uses SMTP protocol) 

SOA is a marker for the start of a zone of authority
* Zone/Domain information- this has important information including things such as admin email address, last domain update, and refresh rate. 

NS is an authoritative name server 
* This shows which server has the DNS records (how to find domain IP) VITAL for loading sites/apps 

TXT means “text strings”
* How readable text is entered into the DNS- nowadays this is used for email spam prevention, ownership verification, but was initially a way to take notes
