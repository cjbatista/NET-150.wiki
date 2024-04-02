In this static routing lab the goal was to understand the limitations of routers and to identify networks that are connected and not connected.
the first thing i did for this lab was try to ping all the routers and computers and the only ones able to connect were their own routers and computers but could not go outside of that network and could not ping outside. we then find the IP address and Default Gateway of the PC's and try to ping outside we are unable to. they fail do to no connectivity. 
the next thing we do is Create Static Routes. we go into R1 and type "enable" and then "config terminal"
and put in the correct routes. we do the same to R2. and we create our own for R3. R3(config)#ip route 192.168.10.0 255.255.255.0 10.10.20.1 
192.168.10.0 255.255.255.0 10.10.10.2
192.168.10.0 255.255.255.0 10.10.10.3
we then show proof of connectivity. and explain show ip route. The command "show ip route" on R1 displays the routing table for the device. It provides information about how IP packets are forwarded based on their destination IP addresses and we did that to R1 and R3

