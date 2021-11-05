# Lab Summary  
The goal of this lab is to examine Wireshark packet captures and understand how HTTP works behind the scenes.
# Useful Commands and Instructions  
Using the packet filter is one of the most helpful tools in Wireshark; for example entering "dns", "tcp", and "http" into the search bar provides a smaller packet pool to sort through when looking for certain information.
# Problems and Troubleshooting  
In order to see the packets properly, I needed to flush my DNS using `ipconfig /flushdns`. Using an incognito window also helped when ensuring that the TCP three-way handshake shows up in the packet capture.
# Tech Journal Questions  
### How are you feeling about your packet capture skills? Please explain and give examples of your response.  
After spending more time in Wireshark, I feel much more comfortable navigating through the packets and understanding where to find information within the packets. Something I would want to improve on is my familiarity with filtering packets, and adjusting the background settings to make life a little easier as the capture size will inevitably increase over time. I was easily able to locate the HTML response within the line-based text data, and most of the packets were found with a simple tcp filter.
