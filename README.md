# Small-Office-Network
Created a small office network with 4 PCs,1 switch, 1 router, and server. Configured DHCP on router and Static configs for server.
<img width="1703" height="1125" alt="Basic small office LAN" src="https://github.com/user-attachments/assets/54267fa8-1907-4717-a535-790505e05c63" />
Documentation:
Objective was to configure a small office LAN with one router, one switch, four PCS and one server. Router provides DHCP to client PCs
Devices: Router, Switch, 4 PCs, 1 server 
IP Addressing:
R1 G0/0 192.168.1.1/24
Server 192.168.10/24 Gateway 192.168.1.1
PCs IP addresses: DHCP Gateway 192.168.1.1
Verification:
-PCs recieved DHCP addresses
-PCs could ping router
-PCs could ping server
-Router showed DHCP bindings
