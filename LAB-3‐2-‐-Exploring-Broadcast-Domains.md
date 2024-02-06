LAB 3-2 - Exploring Broadcast Domains
Goals:
Observe and explain the importance of ARP and layer 2 broadcasts
AN ARP is a broadcast through the LAN that requests a signal. 
The first thing we do is send out a ping request to google through 8.8.8.8 and look through Wireshark and go through the request packet. we do this through the search bar looking for ICMPs and look for the reply. we look for What is the source MAC address? What is the destination MAC address?
The next thing we do is ping someone nearby and look at their source and destination MAC address. we find that they are the same due to them being on the same network and packets.  but the source and destination are flipped 