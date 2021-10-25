# Lab Summary 
The goal of this lab is to examine packets on Wireshark in order to better understand how the TCP and UDP protocols work.
# Useful Commands and Instructions 
The filter option is incredibly helpful when searching for packets- entering "udp" or "tcp" can simplify the search process greatly. 
 
The "conversations" window under the "Statistics" tab is an easier to read way to view how many bytes were sent from browser to server and vice versa.
# Problems and Troubleshooting 
The sequence number when analyzing the TCP packet was 9 digits long instead of 8 digits long, which is unusual given that these are usually 8 digits long (32-bit). This was because the number was being presented in base-10 instead of hex, which is what the computer uses- in hex those numbers are 8 digits.
# Tech Journal Questions 
### What was something new you learned?
After examining the packets and seeing that the number presented in Wireshark for the Seq # and Ack # were sometimes larger than 8 digits, you explained to me how Wireshark presents the numbers in base-10 as opposed to hexadecimal, and because of that, the numbers could potentially be longer than 8 digits when written in base-10 (ASCII characters).