Lab 2-1: Intro to Packet Tracer and Deploying/Pinging Devices

The first thing I did to start is open packet tracer and start to deploy devices with 6 PC's and two switches. we then want to connect the PC's to the switches using a copper strait cable through the fastethernet0 line. and in order to connect the two switches we need a copper cross-Over cable and select Gigabit0/1 and connect the two switches
After connecting your system the next thing we do is see if it works by trying to ping the computers. we add in a mac address to the PS's and see if we can ping them. we do this by going into FastEthernet0 in PC 1 and adding a mac address and subnet and go into the desktop to access command prompt. This will send 4 packets from PC0 to attempt to make a connection with PC1. If successful, you will see replies from PC1 appear in the terminal.

Things to consider:
How do you deploy workstations and switches in Packet Tracer?
we deploy workstations and switches in packet tracer by looking in the bottom-left corner, and find a toolbar with various devices. and Click on the "End Devices" tab. And drag and drop a "Generic PC" to the workspace and a "2960 Switch"

How do connect these devices with cables?

in the tool bar find the Connections. Click on a device to select it. Click on the desired port of the device to open a small menu. Drag the cable from the small menu to the port on the other device that you want to connect. By connecting devices with the appropriate cables, you simulate the physical connections in a network.

How do you access the command-line terminal on a Packet Tracer PC?
Click on the PC in the Packet Tracer workspace to select it. Click on the "Desktop" tab. Within the "Desktop" tab, look for an icon that represents the command prompt (CMD) or terminal. Once the command prompt or terminal window is open, you can type commands 