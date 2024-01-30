Lab 2-2 - Observing LAN Activity
goal was to understand the role of a MAC addresses in LAN communication and understand Wireshark. 
The command used to start this lab was ipconfig /all to find the default gateway IP address in our command prompt.
we then start up Wireshark and start to track what we are pinging. the first thing we ping is our default Gateway that we kept track of via campture.
we then record the source and destination through Wireshark. 
After we ping our default Gateway we ping https://www.timeslive.co.za/ this website with the command ping timeslive.co.za and Record:the source and destination MAC addresses

What is a MAC address and what are its components?
A MAC address, or Media Access Control address, is a unique identifier assigned to network interfaces for communications on a network. It is a hardware address that is associated with the physical network interface card (NIC) or network adapter of a device. Devices use MAC addresses to identify and communicate with each other on a LAN, and routers use them to determine how to forward data packets between devices.

How to get a MAC address.
On Windows:
Using Command Prompt, Open the Command Prompt and type ipconfig /all in order to find the mac address on windows or go through setting then network and internet and hardware properties 

What is Wireshark and how to use it. 
Wireshark is a network protocol analyzer, or an application that captures packets from a network connection, such as from your computer to your home office or the internet. Packet is the name given to a discrete unit of data in a typical Ethernet network. Wireshark is the most often-used packet sniffer in the world. It's widely used for network troubleshooting, analysis, software development, and education. 
in order to use Wireshark you must download it and then scelet a network interface for it to capture and then click the red box to stop. to Analyzing data captures you want to click the line that you wish and and click the dropdowns.


How to find a protocol in Whireshark.
in order to find the protocal in wireshark you have to use the filter to focus on the packet that you want. likke HTTP, ICMP, ip.addr etc..
