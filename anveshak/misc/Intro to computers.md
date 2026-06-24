1's complement
if we want signed integers we can put most significant bit for eg in 8 bit as negative 
like -128 so now positive number are from 1 to 127 and negative from -127 to -1
and its easy as well just flip all the bits for negative of that number eg 
1 = 00000001, -1 = 11111110, but problem is 0 has 2 representation
0000000 and 11111111 
so to fix ths -
2's complement
just add 1 after flipping so now we have -128 to 127 total number


#### IO PORTS
4 types of IO ports 
Parallel - binary data available simulatenously on a group of lines
Serial - binary data one bit at a time
analog - data as elecitrical voltage/current/power
Time - data as period/frequence/pulse width or phase shift

##### GPIO (general purpose input output)
![[Pasted image 20250131013436.png]]
now in these ports there are lots of IO pins now parallel means that eg port E has parallel IO pins it mean all 6 of its pins can give their IO parallely etc

bus is connected with all ports to exchange information etc
lets look at Port F

![[Pasted image 20250131013711.png]]

here PF0 and PF4 is connected to switch and PF1,2,3 is connected with LEDs

(some part realted to registers will do this after compliting registers)

#### Memory
we have 32 bits for address hence 2^32 addresses in which its divided like this
![[Pasted image 20250131024708.png]]
each address has 8 bits for memory
for storing 16 bits we will need 2 bytes now these 2 bytes can be stored in 2methods -
Little Endian = least significant byte at lower address
Big Endian = most siginifacnt at lower address
![[Pasted image 20250131030628.png]]
for ascii there's no endianness
now for memory map we have an AREA psuedo-op which basically defines the memory mao shown above
like in assembly
>AREA |.text|, CODE, READONLY 

here we defined a .text file as code and read only so stores in ROM

EQU Pseudo-op is used for giving address to IO ports etc
SPACE Pseudo-op is to reserve a specific set of memory for vairables etc
like SPACE 4 will reserve 4 bytes of memory in RAM for an array or variable etc
THUMB Pseudo-op tells assembler to generate thumb code(idk what it is)
EXPORT Pseudo-op is when our code is divided into seperate files we can call or access data through this by creating labels in part of code
B (branch) instruction : it causes program to jump to a part of the code by using label, so for loop function we can jum again on loop label

eg code
        AREA |.text|, CODE, READONLY   ; Define code section (ROM)
        EXPORT Start                  ; Make Start visible to linker
Start
        MOV     R0, #0                ; Initialize R0 register to 0
        B       Loop                  ; Jump to Loop, creating an infinite loop

Loop
        ; Code to perform some task goes here
        B       Loop                  ; Keep looping indefinitely

        AREA DATA, DATA, READWRITE    ; Define data section (RAM)
Stuff
        SPACE   4                     ; Allocate 4 bytes for Stuff variable




