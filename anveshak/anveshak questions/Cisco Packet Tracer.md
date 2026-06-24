ipconfig for seeing ip address
ipconfig /all for seeing physical or mac address
to see if both are reachable are not use ping ipaddress it will send 4 packates and receive 4 acknowledgements hence good

flow control = if sender is fast reciever is slow its messed up for that flow control
response timeout = sender waits for some time for acknowledgement to come from reciever

ip address = 32 bits = city
represented in decimal
ipconfig

mac address = media access control = apartment
for reaching right computer
every node in lan is identified by mac address
routers need ip address 
switches need mac address

ipconfig /all

mac address are physical address and unique (ip can be changed)
48 bits
represented in hexadecimal

network topoly lite bus, star ring mesh hybrid etc

port addressing = person (from 0 to 65535) = 16bits
for reaching the right process inside computer
port = communication endpoint
- fixed port
- dynamic port numbers 
like eg youtube has port number 64323 etc
to see you can go to resource monitor

- port related thing = transport layer
- ip related things network layer
- mac address = data link layer



### Basic networking command
ipconfig = ip address, subnet mask
default gateway give ip address for router connected to our computer

ipconfig /all = mac address

Domain name server
if we give google.com name it gives us ip address of that name through DNS

nslookup we can just give name and gives us its ip address

to check if our computer and some computer is able to connect or not
ping ip1 ip2
we sends 4 packets and we receieve 4 acknolwedgement if connection is reachable
request timed out when we dont recieve acknowledgement

tracert = trace route ip2
ip2 is ipaddress of computer we want to trace its packets
in output you will see ip address of various routers in between the communication

and max it shows is 30 (30 hops)
obv 1st router it shows is default gateway of that computer
this braodcast flood entrie network and thats a problem
runs in half duplex mode
but hubs are cheap

#### Hub
works at physical layer of osi model
it has multiple ports
used to set LAN

when a packet arrives at one port it is copied to other ports
other computers reject if it was not for meant that and accepting computer sends an Acknowledgement, same other computers reject this ack


#### Switch
a connecting device for establishing local area network
unlike hub switch has memory
switch stores ip address and mac address
switch is layer 2 device, hub is layer 1 device

switch has n number of ports
if some computer to connected port 1 sends data it is broadcasted to all the other nodes in hub
but in switch only to the desired computer data is sent

we can see mac addresses by going in command in switch
type EN to enable
the  #show mac-address-table

also in hub works at physical layer
and switch works at data layer

hub is half duplex (can receieve and send but not simultaneously)
switch is full duplex 

#### Router
we cannot connect computers with ip addresses like 10.x.x.x and 200.x.x.x 
switch can only connect for LAN and thus we need Routers
it connects two different networks (like 2LAN or Lan and isp etc)

it is layer 3 device
router stores routing table (switch sttored mac addresses)







