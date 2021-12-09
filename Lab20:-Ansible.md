# Lab Summary 
The goal of this lab is to use Ansible to manage Linux servers (a central location to manage many servers).
# Useful Commands and Instructions 
`sudo apt update` update packages before installing ansible.
 
`sudo apt install ansible` install ansible
 
`cd /etc/ansible` 
 
`sudo nano /etc/ansible/hosts` 
 
Within the config file, insert the relevant hosts (in my case 10.0.5.3 and 10.0.5.4, I used the hostnames FOX and NEYO instead of the IP).  

On the Linux Workstation, enter the following to setup and copy a SSH public key over to the remote systems so that they can be accessed from the Linux Workstation: 
 
`ssh-keygen -t rsa -b 4096`  

`ssh-copy-id champuser@FOX` replace "FOX" with the hostname of one of your CentOS machines 

`ssh-copy-id champuser@NEYO` replace "NEYO" with the hostname of one of your other CentOS machines
 
run `ansible all -m ping -u champuser` to run a connectivity test- in this case you would replace **champuser** with the applicable user. 
 
When done properly, it will return "ping" and "pong". 
 
After gaining an SSH connection, it is time to setup the playbook.

Using the link in the lab, there is a template for the playbook that installs Nginx onto CentOS systems. Use nano or another text editor to create a .yml file, I named mine **nginxplaybook.yml**. Paste the text from the link into the newly created file, and note the section called **hosts**. On the other side of the colon I entered in **centosnginx**. This term will be used in another file, so be sure to use whatever term implemented here in the other file where specified.  
 
Go back to the **/etc/ansible/hosts** file and delete the IP addresses you put in earlier. (assuming your DNS is properly set up to recognize hostnames) instead type in the hostnames of the system. I appended the following to the bottom of the /ansible/hosts file:

`[centos7:vars]` 
 
`ansible_user=USER` (I used champuser)
 
`ansible_become=yes` 
 
`ansible_become_method=sudo` 
 
`[centosnginx:vars]` (this is where that playbook name comes into play!) 
 
`ansible_user=champuser` 
 
`ansible_become=yes` 
 
`ansible_become_method=sudo` 
 
`[centos7]` 
 
`FOX` (replace this with the machine that has apache installed)
 
`[centosnginx]` 
 
`NEYO` (replace this with the machine that you want to install Nginx on using the playbook)
 
`# END OF CONFIG FILE` 
 
Once you have edited the file as shown above, you will not only have separated the machines to run the specific machine to install Nginx, you also setup the machines so that they require sudo authentication (so make sure whatever user is being inputted has sudo privileges). There appear to be two **vars** and **centos** sections because one of them is for the centos machines with apache, and the other is for the ones that will have Nginx installed on them. Close the file, and now it is time to run the playbook to remotely install Nginx: 
 
Run the command `ansible-playbook -K nginxplaybook.yml` (note that this command would be adjusted for the name you gave the playbook .yml file). When this is run, you will have to authenticate as the sudo user (this is what the "-K" switch is for). If the system runs as planned, the **TASK [Gathering Facts]** should return a green "ok: [NEYO]" message (NEYO would be replaced with the applicable hostname). The other four tasks should return an orange "changed: [NEYO]" message if it is the first time running the playbook. After a second time all of the tasks should return "ok", since there are no new changes to be made.
# Problems and Troubleshooting 
An initial issue with this lab that I faced was changing the user type when running the ping command- I had it set to root when I needed it to be set to the current user (champuser). I also had some issues trying to set up the playbook. I ended up copying the playbook information into a .yml file in the /etc/ansible directory on the Linux workstation and then because it was a template there needed to be a index.html file for it to run. This eventually worked, however, there were some inconsistencies in the files that was preventing proper connections.
# Tech Journal Questions 
## What did you like the most and least about this lab? 
I enjoyed that we did a comparison of some of the services that are available, as it provides us with perspective on when it may be appropriate to utilize a certain tool or service over another- it also took a bit of outside research to find the answers to most of the deliverables here, which was a good challenge. After finishing the lab, I think my least favorite part was likely troubleshooting the tech issues beyond the lab itself (although AWS going down is a little out of our control!).
