# Lab Summary 
The goal of this lab is to set up a secondary domain controller which is operated via a command line and then setup remote access to avoid the need to work directly through the domain controller itself, and instead use another workstation. The remote access is intended to be setup with RSAT.
# Useful Commands and Instructions 
* `sconfig` is used to adjust network settings (IP, gateway, hostname, DNS server, domain, etc.)
* `Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools` installs active directory domain services
* `Get-Command -Module ADDSDeployment` shows available cmdlets (useful after installing)
* `Install-ADDSDomainController -InstallDns -Credential (Get-Credential parker.local\Administrator) -DomainName parker.local -SafeModeAdministratorPassword (ConvertTo-SecureString -AsPlainText "SUPERSECRETPASSWORD" -Force)` is the command to promote the server to a domain controller. (Use a different password)
* You can add multiple addresses for DNS in the dhcpd.conf file by separating the addresses with commas.
* `Set-DnsClientServerAddress –InterfaceAlias Ethernet0 -ServerAddresses 127.0.0.1` is the command used to set a device to itself for DNS queries (in this case AD02)

# Problems and Troubleshooting 
It was important that I payed close attention to which machine I was configuring, since both wks-02 and ad-02 were being configured. When setting up networking tools, I had to navigate through the `sconfig` menu a couple of times to orient myself with the formatting before applying changes. When attempting to promote the system to a domain controller, I had to change the safe mode password.

# Tech Journal Questions 
### What did you learn new from this lab?
I had never worked with `sconfig` before, and the process for editing network information (in addition to domain info, etc.) actually seems easier this way compared to using the GUI. This provided me with a good example of when the terminal is more efficient.
### What part of the lab caused you any problems?
See "Problems and Troubleshooting".
### What additional questions do you have?
Is there a limit to the number of replications of AD there are? Say you wanted 4+ backups of the systems spread out? 