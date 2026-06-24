A file descriptor is an int kernel gives your program when it opens something
## Networking overview
networking is just exchanging the data between 2 or more computers 

- a  way of identifying the source and destination compters 
- a way of maintaining data integrity 
- a way off routing data from 1 computer to another out of billions 


data we send is split up into individual packets of varying number of bytes (eg 83kbs -> 50 or 60 packets)
each packet is individually sent as space permits then computer reconstructs the data from individual packets

a **server** is a program that listens for incoming connections, accepts them and then recieves a request and sends back response to client

network = hardware, os controls hardware and we write _sockets api_ to control hadware

# Sockets
every socket is a file descriptor, sockets communicate by reading/writing to file descriptor 
listening socket : one socket listens on a particular port at an IP (server socket)
connected socket : other socket reaches out to the other to form a connection(client socket)

the data is usually stored in a buffer = array in memory that holds until we read it 

blocking means that a thread waits until an event occurs 

lets go little into os
	process = program in execution, each process has its isolated memory, code, data, stack, heap etc
	and its own file descriptors, environment, registers
now one process cant directly access another, for that we need IPC, pipes socket, shared memory etc
	thread is the smallest unit of execution scheduled by os
	a process can have multiple thread, they all share same memory space but each has its own stack + registers
now they can communicate faster but they can also corrupt each other's data

now cpu scheduler manages this which thread (out of all processes) gets cpu next, if a thread blocks (like if it has time.sleep sort of stuff) then it marks it as waiting and does another threads meanwhile 

now what is *blocking method* it means, the calling thread is waiting state so os scheduler wont give it CPU until awaited event happens
*non-blocking/async* thread doesnt give up cpu

now say we have only 1 client for this blocking is fine 
we will have 1 thread thats waiting 

but if we have 1000 clients we will need 1000 threads that all are waiting

thats why non-blocking comes in
its like "dont block, just return immediately if nothings there"
and loop this 

much smarter way is event driven IO
that is wake up when this socket is ready
so now it doesnt block and is efficient 

## Type of Sockets
network sockets : use network to communicate 
unix sockets : they do not use network

we obv want to focus on network sockets

1. Stream Socket
	connection oriented socket where delivery of packet is guaranteed (client and server establish some logical connection first like handshake etc)
	and we will get in correct order too
	uses *TCP* protocol 
	web browsers use stream sockets under the hood
2. Datagram Sockets
	connection-less sockets, client doesnt make a logical connection instead it throws packets and pray for its delivery
	order of messages are also not maintained
	uses *UDP* Protocol 
	it might sounda bad but its good in streaming etc where even if some frame drops are acceptable if we get fast playback
3. Raw Sockets
	here we need not use any specific protocol and can even implement our own
	other sockets doesnt give us acess to protocol headers that are broadcasted with payload , but here we can modify it 
4. Sequenced Packet sockets
	(i dont understand this, related to message boundary)

### Sockets working under the hood (basic)
- In Unix/Linux, **everything is a file** (normal files, pipes, terminals, sockets, devices).
- OS represents each open resource with a small integer = **file descriptor** (FD).
    - Example:
        - `0` = stdin
        - `1` = stdout
        - `2` = stderr
        - `3+` = sockets, files, etc
When you open a socket, the kernel gives you an FD.

a socket is endpoint for communication, represented by an FD
at os level it is just a struct in kernel memory holding 
protocol : tcp/udp
IP + Port (IP = which computer, port = which program)
Buffers = read/write queue
state = listening, connected, closed etc

when we do 
`write(socket_fd, "hello", 5)`
kernel copied "hello" into socket's send buffer
since socket is a file we can use the sys calls like write read

then kernl -> NIC (network interface card) Hardware -> network cable/ antenna = packets fly out

now when we create a socket say sock_stream using socket sys call
kernel allocates struct socket gives an FD links with TCP and all

now we do Binding for server, it attaches socket to an IP and port
and store in socket struct
then we do Listening which creates a queue 

now we do Connecting for clients

# Layered Network Model
ip address = identifies computer on internet
mac addres = interfaces or network adapters are given a specific unique name 
port = programs talk through ports
TCP = transmission control protocol, responsible for reliable, in order data transmission (stream sockets use this)
UDP = like TCP but lighter weight, doesnt gurantee reliableness

Interface : (Like netwrok Interface (NIC)) the netwroking hardware ususally 2 = wired ethernet interface adn wireless ethernet interface, each interface has an IP and Mac address 
os names of interface are like wlan2 , eth2 etc

header : Some data that is prepended to some other data by a particular protoco, like TCP = error detection and correction info 
something like HTTP would includelength of data, date modified etc


### layered network model
data is encapsulated in different layers of protocols 
protocols are responsible for different things, e.g. describing data, preserving data integrity, routing, local delivery, etc.

lets see an HTTP request:
	browser says GET / HTTP/1.1 (send data to that computer on port 80)
	os takes over, "OK, you asked me to send this over a stream-oriented socket, and I’m going to use the TCP protocol to do that and ensure all the data arrives intact and in order."
	now os takes the data wraps it in _TCP Header_ now since we need to send this to some _ip address_ we use _IP protocol_ 
	so now entire _TCP-HTTP-Data_ and wraps IP around
	so now data looks like this _IP-TCP-HTTP-DATA_
	and if the ip is not reachable it sends to router and so on 
	in the end the sending os, it looks for the mac address(or ethernet address) and sends data like 
	_Ethernet-IP-TCP-HTTP-DATA_ 

computer with the destination, sees ethernet header and unwraps it11fi