# Lab Summary 
The goal of this lab is to consolidate future Linux accounts using Windows ADDS. (Linux has local accounts, and it is not productive to go through each device and remove the account)
# Useful Commands and Instructions 
### Package Install/Setup on CentOS 7
`yum install adcli sssd authconfig realmd krb5-workstation oddjob oddjob-mkhomedir` will install the necessary packages to add Linux to the Windows Domain (in the context of this lab, parker.local)  
 
`realm list` shows the current realms- when beginning, this should be blank. 
 
`realm discover parker.local` will search for a domain and show the configuration and required packages. 
 
`realm join --user=Administrator parker.local` will join this device to the parker.local domain and then require administrator authentication. Verify connection by entering `realm list` again- it should be populated, and the "Configured" field should have "Kerberos-member" instead of "no" like when we ran the discover command. 
 
run `authconfig --update` and `systemctl enable --now oddjobd.service` to ensure home directories of AD users are automatically created. 
 
run `id parker.local\\Administrator`- you should recieve a response with domain user info. 
 
run `su - parker.local\\Administrator` and then `pwd` to ensure the home directory was created. 
# Problems and Troubleshooting 
Initially, some of the commands included in the first tutorial did not work properly- I troubleshooted this by utilizing another resource and looking at the difference in commands. This fixed the issue, since the other resource had slightly different syntax in the commands which went through properly. It is likely that it was the incorrect version of CentOS, however in my search term and on the first site used it did specify 7.
# Tech Journal Questions 
After finishing this lab, I am wondering if there are ways to do this across all Linux distributions, and even for other OSs, such as IOS?