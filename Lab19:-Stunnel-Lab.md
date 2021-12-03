# Lab Summary 
The goal of this lab was to configure Stunnel, which uses a TCP wrapper to encrypt TCP protocols. In the context of this lab, both the Mail Server and Web Server were configured to use _smtps_ and _https_ for encryption, respectively.
# Useful Commands and Instructions 
In the Linux terminal, run `sudo yum install stunnel` to install **stunnel**.
navigate to the `/etc/stunnel` directory and create a config file with `sudo nano stunnel.conf`. 
Add the following into the config file:  

`[https]` 

`accept = 443` 

`connect = 127.0.0.1:80` 

`cert = /etc/stunnel/stunnel.pem` 
 
Next create a key and use that key to create a certificate: 
`sudo openssl genrsa -out key.pem 2048`. After running this command you will be prompted to fill in certain information regarding names and locations. The name of importance is the one titled **common name** which should be filled in with the _fully qualified domain name_.  

Next, the key and certificate need to be moved to the proper directory so that the config file can properly locate the certificate: 
`sudo cat key.pem cert.pem >> /etc/stunnel/stunnel.pem`.  

Finally, use `firewall-cmd` to allow traffic through the firewall, and remember to use the ``--permanent`` switch, as well as reload the firewall for changes to come into effect. 
 
It is also important to note that the port number after the loopback adapter IP should reflect the proper port number for the unencrypted protocol- in this case, port 80 is for http, and thus the loopback apapter should be pointing to port 80, since the http protocol is going to be wrapped in this example. This also affects the "accept" line, in this case port **443** is used for https. 
 
Finally, run stunnel by inputting `sudo stunnel stunnel.conf`.
# Problems and Troubleshooting 
The main and only issue that I encountered in this lab was in regard to transferring the information to use on the mail server. Because the mail server and web server shared the same device, I ended up having to be very particular about naming the config files and making sure that the keys and certificates were different, because if the naming was the same, the information would be overwritten.
# Tech Journal Questions 
N/A