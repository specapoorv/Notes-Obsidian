# CAN
Arbitration:
opposite logis states = 0 is high, 1 is low
so Can Ti transcievers have their own driver and receiver input pins pulled high internally

if 2 nodes A and B try to transmit simulatenously the first bit in which, A node sends dominant(0) and other is recessive(1) then node 1 message is listend by all other nodes, B also
transceiver node always listens to it its own transmission as well
this propagation delay of signal to go from sender to reciever is used as qualitative measure of CAN transceiver called *loop time*

so how does other node knows its bit is overwrriten by someone'sdominant bit
its because that node knows its own transmission and also the main transmission in can bus
so it compares and sees that its not matching hence stop
![[Pasted image 20250311021103.png]]
(this functionality is part of physical siganling layer)
#### Message Types
##### Data Frame = normal frame
arbritration field(11 bits + 1 RTR bit or 29 bits + 1 RTR bit), data field, crc(16 bit checksum) and ack
##### Remote Frame
its purpose is to request data from another node
it does not contain actual data
another node that sends the data should have the same identifier bits as requesting node only the RTR bit = 0 in sending and in receiving RTR = 1
##### Error Frame
sent when any error is detected like stuff error, bit error, crc error ACK error, form error  etc
1) bit error (by transmitter)
	= when transmitted 1 but readback was 0 
	 obv in arbritration or ack its not considered bit error
	 crc delimeter, ack, eof not part of bit error if more than 5 ocnsecutive bits found, because they are fixed length and every node knows its gonna come nex so their synchronisation doesnt drift off, and it resynchronize the moment next dominant bit comes obv
2) stuff error(by reciever) :
	 from SOF to CRC if more than 5 consecutive bits are present then stuff error
3) CRC error (by receiver):
	 receiever calculates its own transmitted data's crc and matches it if unmatched = crc error
4) ACK error (by transmitter):
	 after crc field transmitter sends ACK a recessive bit then any receiver makes it dominant as part of acknowledgement, if it reads recessive then ACK error
5) Form Erro:
	some fields with fixed data lengths if they are not as they should be form error

in error frame
here bit-stuffing is disabled so we can send 6 consecutive bits 

if 6 consecutive dominant 0 bits = error active state
if 6 consecutive recessive 1 bits = error passive state
and after that 8 consecutive recessive 1 bits = error delimiter

node eneters passive error state when its error counter reacehs 128 but is still below 255

each node has 2 counter = 
TEC (transmit error counter) 
REC = 

when TEC or REC >= 128 == passive error state
TEC >= 256 == bus stops

![[Pasted image 20250311140945.png]]


https://medium.com/@mohammednumeir13/can-protocol-can-error-detection-and-fault-confinement-c13c2cdea2ed


# CAN BUS - Beginner'sguide
sends data at high speed at low cost and communication between different devices 

b/w can H and can L we need 1 twist per inch
at the end we need termination resistors = 120 ohm each
<30 cm distance b/w nodes and can bus = stub lenght 

why we use 2 wires and not 1 :
because it helps inesillience to noise and interference
![[Pasted image 20250311232930.png]]
in single wire if there are some voltage spikes due to noise it can cause problems
we can fix it by increasing signal voltage (from 5 to say 12v) and that will increase the signal to noise ratio but it has its own problems

how 2 wires fix it
this time both wire(signals) will have voltage spikes so it will cancel out
because in can we see *differential signaling* that is the difference between voltages in can H and can L
![[Pasted image 20250311233304.png]]
thats why we also twisted pair
also, both can h and can L wires will also produce noise, but because when can H is high can L is low and when can H is low, can L is high they both cancel
their own electromagnetic waves hence no noise

why resistors at the end
when there's no dominant bit at the can bus we want the bus to be pulled down at recessive state
resistors keep the bus lines at the same voltage, when not driven by transmittor

which is done by this resistors
also if we sends a signal we dont want it to come back which is nullified by the transmission resistors
"The CAN bus is a combination of high and low level when the signal propagates. When the electrical signal propagates in the wire, the length of the wire harness is limited, which means that the original propagation medium of the electrical signal is copper wire or aluminum wire, which changes when the terminal is removed. It becomes air, and the transformation of this medium produces reflections, like the flow of water is blocked in the tail of the test tube (flat), and the water will come back. The same is true for differential signals. Instead of adding resistance to the two terminals, the reflected wave and the incident wave of the CAN node will interfere with each other, which will result in the occurrence of an error frame. If the error is more, the node stops transmitting the message, which in turn affects the communication."

rule of transmission resistors is their resistance should be equal to charactersistic impedance of twisted wires

reason for termination resistor

![[Pasted image 20250402133001.png]]

first = telegrapher's equations
![[Pasted image 20250402132629.png]]
![[Pasted image 20250402133046.png]]

![[Pasted image 20250402132714.png]]
impedance of transmission line




termination basics
for high speed digital logic = shorter rise and fall time and long transmission line
