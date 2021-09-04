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
* The Domain Name System (DNS) is a mapping tool used to associate domains (written names) with IP addresses- this mapping allows the user to input alphanumeric characters and the computer can work with those characters as an IP address (if the site exists). My research showed me the difference between an authoritative and a recursive DNS server- an authoritative DNS server is the last step in the hierarchy, meaning that it will have the information needed to translate a domain name into an IP address if the previous reliant systems did not have that information stored in their servers. This lends itself to a recursive DNS server- which is where a computer "looks" for the corresponding IP if the cache doesn't have the data stored. An example of a recursive DNS server is an Internet Service Provider (ISP). [Reference](https://www.thousandeyes.com/learning/techtorials/dns-domain-name-system)
* Active Directory in the context of domain services is an organization tool which makes accessing account information and related data convenient. This data storage is hierarchical, and there is an indexing system so that finding data is efficient. People with the permission, such as administrators, have greater access to data in the directory. The AD is part of the Windows Server, which has multiple releases- this lab uses the 2019 Windows Server. [Reference](https://docs.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview)
