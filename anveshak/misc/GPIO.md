![[Pasted image 20250214174102.png]]
inside of a GPIO
if enable = 1 then GPIO = input and = 0 then output
inside input and output buffer
![[Pasted image 20250214174210.png]]
NMOS AND PMOS are [[MOSFET]] transistors in which gate and drain is connected together
#### input buffer
when pin is High then not gate turns it into 0 voltage and PMOS turns on and connects vcc to MCU
*note PMOS turns on because gate-drain voltage is 0 and source voltage is vcc (3.3 or 5v) that is gate-dran V < source V thats why PMOS turns on*
similarly when input is Low then NMOS turns on (PMOS TURNS OFF) and connect MCU to Ground
also NMOS is turned off for high pin because both gate and source at 0 voltage
by default GPIOS are in input mode, in some GPIOs are in *floating* or High impedance mode that is neither connected to vcc nor ground
and due to circuit noise, there could be some voltage which could turn on both transistors and hence vcc to ground leading to power loss

##### Modes of Input buffer
1) Floating/ Hi- z state
pin should be never in floating because of power consumption to avoid this we can use Pull up or pull down resistors
![[Pasted image 20250214181910.png]]
in  pull up 
when switch is open then vcc connected to buffer hence logic is 1 i.e pin is set to 1 
so PMOS is open i.e connecting vcc to MCU like earlier
if switch is pressed then current will flow from vcc to gnd and pin will read 0 connecting gnd to MCU
obv switch is outside the board and we can tell our board to add pull-up resistors through code

pull down works exactly opposite

2) Schmitt Trigerred input
![[Pasted image 20250214182616.png]]
here no MOS is used but a schmitt trigger is used which is a voltage comparator that turns on only when the input voltage gets pass a threshold
so its very good for noisy signal also we will need to use pull up/down resistors as well in this
![[Pasted image 20250214183541.png]]



#### output buffer
again same if High voltage then PMOS turns on hence vcc to output, called push phase (pushing current)
and if Low Voltage then NMOS turns on hence ground to output, called pull phase (pulling current)

##### Modes of output buffer
3) push pull same as above
4) Open Drain :
in this there in no PMOS so either the pin is connected to ground or is in floating state
to avoid floating state we can connect [[pull-up resistors]] to drain of NMOS
![[Pasted image 20250214181427.png]]
when we apply High signal NMOS remains off but due to pull up resistor pin gets connected to VCC





