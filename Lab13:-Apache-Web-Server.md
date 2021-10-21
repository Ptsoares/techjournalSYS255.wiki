# Lab Summary 
The goal of this lab is to install Apache Web Server onto the Mail01 server (Mail01 does not have as much traffic and thus is being used to multitask)

# Useful Commands and Instructions 
### Creating the A record for web01.parker.local:
First, log onto wks02 (or other workstation with Server Manager) and select DNS- then navigate to AD02, RT click and select "DNS Manager". Navigate to "Forward Lookup Zones" -> "parker.local", and RT click, select "New Host (A or AAAA)". From here, enter "web01" into the name field, and input the IP address (in this case 10.0.5.4 is the address which is used, the mail01 server). Ensure that "Create associated PTR record" box is selected before selecting "Add Host". The new A record should now be shown on the DNS server. 
### Installing Apache Web Server: 
First, update httpd: run the command `sudo yum update httpd` on mail01 (or ssh into mail01 from wks02 using PuTTY).   

Next, install the Apache package: `sudo yum install httpd`, select `y` to install packages when prompted.   

After installation, use `systemctl start httpd`, `systemctl enable httpd`, and `systemctl staus httpd` to start, establish automatic startup, and check the status of the Apache web server, respectively. 
 
Now the firewall settings need to be adjusted in order to allow Apache traffic through them (run `sudo -i` and authenticate in order to do this): 
 
`firewall-cmd --zone=public --permanent --add-service=http` and `firewall-cmd --zone=public --permanent --add-service=https` will add http and https services to the whitelist so they are not blocked. Don't forget to reload the firewall with `firewall-cmd --reload` to apply changes.  
 
### Setup/Configuration: 
 
Now that Apache is installed and firewall settings have been adjusted, I then created a site directory and sample index where the default page would be located: 
 
Make a directory to place the sample index in: `sudo mkdir -p /var/www/parker.local/html`  
 
Assign directory ownersip: `sudo chown -R $USER:$USER /var/www/parker.local/html`   
 
Ensure default permissions for root: `sudo chmod -R 755 /var/www`  
 
Create the sample index.html page: `sudo vi /var/www/parker.local/html/index.html`  
 
Insert the lab provided html file data into the document, then write and quit the file. Search 10.0.5.4 (or applicable IP) to view this page on a web browser.

### PHP Installation and utilization:

To install php, input `sudo yum install php`, then restart httpd using `systemctl restart httpd`. 
 
`cd` into the parent directory of **/var/www/html** (`cd /var/www/html`) and create a file called "index.php" using vi. Input the php code available in the lab document, and press **ESC**, enter `:wq` and press **ENTER**. This will write and save the code to the file.
 
In order to view the file with the php code, enter **10.0.5.4/index.php** into a web browser. This should output the result of the code (not the code itself).

# Problems and Troubleshooting 
See the tech journal questions**
# Tech Journal Questions 
### What did you think of this lab? What additional questions did you have?
Most of the processes in this lab were relatively straightforward, however I did encounter some hiccups when trying to install php, since certain online tutorials posed multiple modules which were unnecessary in the context of this lab, and that prevented the php code from running properly at first. I had to uninstall the modules and just reinstall straight up php in order for the code to run properly and output on the screen. I was wondering why installing additional modules might compromise running simple php code? Is it similar to how sometimes syntax can change between Linux distributions?