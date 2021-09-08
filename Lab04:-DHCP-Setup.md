# Summary
The goal of this lab is to install and configure Linux DHCP services in the DHCP01 VM and utilize the Wireshark application.
# Useful Commands and Instructions
* Setup of the dhcpd configuration file began with this command (after applying privileged user status): `vi /etc/dhcp/dhcpd.conf`
* Make sure to edit/insert files on new lines where there aren't comments or tilde marks
* To save and exit, hit escape and input `:wq` which writes the file and then quits out of vi back into the terminal.
* Use `systemctl` to start and check the status of dhcp, and then enable the dhcp service so that it starts at boot each time.
* The firewall needs to be enabled with dhcp so that the requests can be allowed in and the service can work properly- this is done with the following commands, which list what is currently active, PERMANENTLY adds the dhcp service to this list, reloads the firewall, and then lists again to check that it has worked properly: `firewall-cmd --list-all`,`firewall-cmd --add-service=dhcp --permanent`,`firewall-cmd --reload`,`firewall-cmd --list-all`
* Remember to exit out of root privileges after completing the firewall setup.
* Access the control panel to change the IPv4 properties on wks01 to obtain addresses through dhcp.
# Problems and Troubleshooting
I had some issues with figuring out where to input data in the vi file, and once I finished I needed to research how to exit out of the insert option and save and exit the file. I also ended up utilizing Powershell's built in ssh rather than installing putty, which works right now, but I may end up having to install putty later on. I was unsure how to filter specific ports in Wireshark, so I looked that up too. Here is an example (what I used in this lab): **"udp.port == 67"**
# Tech Journal Questions:
## Explore 3 other items related to DHCP, and dig into their related Wireshark captured packets:
### DHCP Discover Packet
Discover packets are broadcasted across the LAN, and the computer which needs to be assigned an IP through DHCP is identified via their MAC address (physical address), since their source address is 0.0.0.0 at the time. Since the packet is broadcasted, the DHCP server responds with an offer packet.
### DHCP Offer Packet
The offer packet is sent from the dhcp server and is broadcasted across the network, with sections of the packet containing the offered IP address and the MAC address of the requesting client in the YIADDR field and CHADDR field, respectively. In addition to the IP offer, there is information including the default gateway, subnet, etc. 
### DHCP Request Packet
The client (after receiving the offer packet then responds with a request packet (since the dhcp server hasn't yet verified the address, which is the purpose of this packet). When the DHCP server receives this request, it verifies this information. Fields in the packet can tell the reader which server is offering the lease as well. 
(After this packet is received, there is an acknowledgement (ACK), and the IP is initialized. 
[Research Reference](https://docs.microsoft.com/en-us/windows-server/troubleshoot/dynamic-host-configuration-protocol-basics)