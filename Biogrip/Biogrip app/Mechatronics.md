### Q1
the hand requires one motor for wrist as well as one for each finger to pull on fishing line
for Fingers MG99R Servo is used by many people because torque is sufficient (= 9.4 kg cm @ 6volts), speed is also decent (around 0.17 seconds for 60 degree)

for wrists DS3218 looksk good as Torque is high = 20-21 Kg cm @ 6.8v
size is a little big but fits in the inmoov compartment

we cant use stepper motors because it is an open loop type motor that it it doesnt gives feedback , we can use brushless dc motor with ecnoders but its overkill and also inaccurate 
while linear actuators are just mechanically harder to integrate into Inmoovs tendon based system

### Q2
Tendon Based Actuation mimics the muscle pulling tendons to move joints so
- firstly we can have better control from EMG EEGs 
- it also looks very natural 
- because of tendon based, fingers are lightweight since motors are far from fingers and its also thin so for prosthetics etc it is better
- its simple to maintain and replace or adjust 
- cost efficient

some cons are 
- because tendons can stretch or loosen we need to adjust tension freqently/after heavy use
- due to lack of flexiiblity we may see some lag or delay

### Q3
major steps are :
3d printing the parts
then assembling the finger joints and servos
then tendon routing and anchoring
and finally complete wiring

from what i saw inmoov looks a little complicated to build although its very modular and easy to reproduce, we can face many errors like 3d printing issues, routing tendons seems pain and then mountin servos also we need to insulate the motors to reduce EMI, we could add some ferrite beads inside

### Q4
i dont really know much about materials but we use TPU in anveshak and its the preferred one because its highly flexible and shock absorbing

### Q5
```
intialise servos
set gripAngle = 45 degree
set releaseAngle = 0 degree

interrupt when EEG or EMG available

interrupt service routine
	command = read
	if command == 'grip'
		move servo to gripAngle
	else
		move servo to releaseAngle
```

### Q6
we can add a timer in the loop to check if the last command was not very old to avoid gripping if signal was lost like this

```
intialise servos
set gripAngle = 45 degree
set releaseAngle = 0 degree
set threshold = 3 seconds

interrupt when EEG or EMG available

interrupt service routine
	command = read
	if command == 'grip'
		move servo to gripAngle
		lastCommandTime = currentTime()
		
	else
		move servo to releaseAngle

if currentTime() - lastCommandTime > threshold:
	move servo to releaseAngle
	print signal lost
```

### Q7
we need to evaluate the mechanical and electrical performance a basic test could be to grip and release back and for n cycles we need to measure the servo heating, tendon loosening, joint stiffness and wear and very importantly the servos accuracy and power dips etc too

## Section D

### Q1
1 servo motor idle state = 10 - 20 mA
and stall = max 2.5 A

so average around 3 A for total 5 servos
arduino mega takes up around 70 80 mA
we can use 5v regulated from buck converter or use its onboard regulator
openBCI gangelion takes less than 50 mA

so total current average is 3.2 A and peak 6.2A
energy = I t
for 2 hours that is 
 E = 6400 mAh

so one battery is not enough it will give us only 41 minutes runtime
we can use parallel config of 2 3 batteris for more runtime
or use one battery for servo and 1 for control system

we can use some coloumb counting methods to better understand the battery usage 

### Q 3 
https://www.tinkercad.com/things/37ZSzOkWDFm-servobiogrip
