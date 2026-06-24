based on the video (H Bridge drivers)

 microcontroler gives signals of speed and direction, motor driver carries them to specified motors
 ![[Pasted image 20241209104132.png]]
 similary if v- switch then motor spins ACW, 
 for Switch we have two types;
 - bipolar transistors 
 not much efficient gives voltage drop of total 1.4 V, requires heat sink
 - mosfets 
voltage drop of only 0.2 V

Motor Speed controlled using PWM by which we have slower speed with full torque

These motor driver can control speed and direction by 3 methods
1) PWM input(for speed) + 2 Control lines(for direction, eg 1 high 1 low = forward, 1 low 1 high = backward)
2) PWM input + 1 Control
3) 2 PWM Inputs 



Drivers :
- L298N (reference - https://howtomechatronics.com/tutorials/arduino/arduino-dc-motor-control-tutorial-l298n-pwm-h-bridge/)
module can drive dc motors with voltage b/w 5 to 35 V ,
peak current 3.5A,
continuous current - 2 A
logic unit voltage - 3.3 - 5V

![[Pasted image 20241209111035.png]]
ENA(& ENB)  are used as PWM , IN1 & IN2 are control Lines
![[Pasted image 20241209111229.png]]
see that motor V+ connected to motor supply and 5v logic is connected to 5v in arduino, this is because motor supply can be high arduino takes that supply and gives 5v to our driver, if we dont want  to use 5v we can connect a jumper wire in front of v+ to 5v logic ![[Pasted image 20241209111526.png]]

(code part suryanshu can add his notes here)
other drivers - madhav/ om