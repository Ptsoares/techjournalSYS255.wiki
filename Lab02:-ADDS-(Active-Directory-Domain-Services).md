# Summary
The goal of this lab was to configure a DNS server so that it interacts with the workstation and to create new users so as to avoid using the Administrator account for all of the work- now there are two alternative logon options, a privileged and a non-privileged account. The IPv4 setup on the VM now also points to the DNS server, and there is focus on setting up Active Directory (AD).
# Useful Commands and Instructions
## Windows Machine Setup
* Administrator's password == Domain Administrator's password
* IP of server set to 10.0.5.5, /24 netmask
* Gateway & DNS both set to 10.0.5.2 (fw1)
* Computer name == ad01-SOARES
* Networking confirmed with `whoami`, and `ping www.google.com`
* Ensure that AD is installed by navigating through the server from "manage", "add roles and features", then select "Active Directory Domain Services"
* Server needs to be configured as primary domain controller (promotion) **SET THE HOSTNAME FIRST**
* After forest creation (parker.local), keep close track of the DRSM password
* After restart, login as domain admin as opposed to local admin
* Use of `ping` and `hostname` commands can demonstrate if the hostname and IP can be used interchangeably
* Reverse DNS is necessary to allow the previous bullet- make sure to re-apply properties and refresh view to ensure changed were applied
* Users can be added through the "AD Users and Computers" in the "AD DS" bar in the server control panel
* Domain Administrators are added to group "Domain Admins"
* Any new system that needs to join the domain must refer to the domain's DNS server!!
* A user can be added to a domain through the control panel under the system settings

# Problems and Troubleshooting
Similarly to the previous lab, most of the troubleshooting consisted of navigating menus to find where certain settings were located, and ensure to carefully follow directions so that the correct selections were made during the setup. 
# Tech Journal Questions:
## Explore Active Directory and DNS, and a number of related tech terms.
