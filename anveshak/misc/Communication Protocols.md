# Serial vs Parallel
Parallel - 
![[Pasted image 20250202155157.png]]
as clock sends pulses all other bits send pulses and data i recieved
thats why in series its not needed 

# UART
universal asynchronous receiver/transmitter
- uses only 2 wires for TX and RX
- asynchronous serial communication
- full duplex transmission
transmitting uart is connected to data bus that sends data parallely
![[Pasted image 20250202111046.png]]
baud rate = rate at which max number of bits per second to be transferred
 transmitter generates a bitstream based on its clock signal while receiver is using its internal clock signal to sample incoming data
 synchronisation is managed by having the same baud rate on both devices 
(allowable difference is about 10 percent)

standard baud rates are - 4800bps , 9600bps(most used) etc


since the uart involves parallel to serial and serial to parallel, shift registers are an essential part of UART hardware (trransmitter shift register and receiver shift register)


mode of transmission is in the form of packet
![[Pasted image 20250202115641.png]]
when transmission is not happening, data line (wire connecting tx and rx) voltage is high start bit makes the voltage low level
receiving UART notices and start recording data

parity bit = checks if data received is correct or not
2 types - even parity and odd parity
stop bits set back voltage to high

# SPI
Serial Peripheral Interface
- no need of sending data in packets hence no data interruption 
master - slave relationship (one master can control more slaves as well usually master is mcu and slaves are sensors)
uses 4 wires , upto 10 mbps
![[Pasted image 20250202204747.png]]
MOSI - master output slave input
SCLK - clock signal 
ss/cs - line for master to select which slave, if low that slave is selected, we can connect all slaves in parallel

# I2C

combines best features of SPI and UART, serial communication protocol

- connect multiple slaves
- multiple masters connecting single/multipl slaves

uses 2 wires
1 for send and recieve data
1 for clock signal

### Note
esp32 accepts and sends voltage of 3.3v only so we need to check if say sensors are giving voltage of 3.3 or not and say if H driver will consider 3.3 voltage as high or not
also arudino works on 5v so for both of them to communicate we need to add a level shifter in between 

in [[GPIO]] see about push-pull mode and open drain mode
for UART and SPI use push pull but for I2C use open drain



