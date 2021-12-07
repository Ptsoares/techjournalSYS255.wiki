# Lab Summary 
The goal of this lab is to use Ansible to manage Linux servers (a central location to manage many servers).
# Useful Commands and Instructions 
`sudo apt update` update packages before installing ansible.
 
`sudo apt install ansible` install ansible
 
`cd /etc/ansible` 
 
`sudo nano /etc/ansible/hosts` 
 
Within the config file, insert the relevant hosts (in my case 10.0.5.3 and 10.0.5.4).  

On the Linux Workstation, enter the following to setup and copy a SSH public key over to the remote systems so that they can be accessed from the Linux Workstation: 
 
`ssh-keygen -t rsa -b 4096`  

`ssh-copy-id champuser@FOX` replace "FOX" with the hostname of one of your CentOS machines 

`ssh-copy-id champuser@NEYO` replace "NEYO" with the hostname of one of your other CentOS machines
 
run `ansible all -m ping -u champuser` to run a connectivity test- in this case you would replace champuser with the applicable user. 
 
When done properly, it will return "ping" and "pong".
# Problems and Troubleshooting 
An initial issue with this lab that I faced was changing the user type when running the ping command- I had it set to root when I needed it to be set to the current user (champuser). I also had some issues trying to set up the playbook. I ended up copying the playbook information into a .yml file in the /etc/ansible directory on the Linux workstation and then because it was a template there needed to be a index.html file for it to run.
# Tech Journal Questions 
See lab for responses