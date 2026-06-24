![[Pasted image 20250214170400.png]]
lets make this basic circuit and we'll code this using [[pull-up resistors]] read how they work in [[GPIO]]

 ```run-python
print("samvedh is god of chutiyas")
 
```

```run-c
const byte ledPin = 13;
const byte buttonPin = 2;

volatile bool toggleState = false;

void checkSwitch() {
	if (digitalRead(buttonPin) == LOW) {
	delay (200);
	toggleState = !toggleState;
	digitalwrite(ledPin, toggleState);
	}
}

void setup() {
	pinMode(ledPin , OUTPUT);
	pinMode(buttonPin, INPUT_PULLUP);
}

void loop() {
	checkSwitch();
}
```
see how INPUT_PULLUP works here it basically adds a resistor in between (see [[GPIO]]) and what happens is
so when you will press the switch LED will be on and when you again press it it will turn off 
due to our code logic we can use it as mentioned above
our mcu is running checkSwitch again and again
so it will see if buttonpin is low or high and then delay by 2 seconds 
because of this delay when you pull your hand away it wont record that state change
so if button is pressed when mcu was running checkSwitch just before delay 
it will change the toggle state and work as we want

but lets change something, lets add some delays (which could happen because mcu might be doing some other work at that time in complex models)

```
void loop(){
	checkSwitch();
	delay(5000);
}
```
lets just add this delay so mcu checks pin then waits 5 second at that time whatever you do at your switch nothing would happen to LED 
and thats a problem

![[Pasted image 20250214203642.png]]
![[Pasted image 20250214204116.png]]
to use this -
`attachInterrupt(digitalPinToInterrupt(pin), function, mode)`
add this code in setup 
there are 4 types of Mode -
1)
but we might want to use more than 2 pins for this (arduino uno only supports 2) these 2 pins are hardware interrupt pins that is there are special hardware to detect these changes and direct to ISR Function
for using other IO pins we can use 
###### Pin change Interrupts
we can even use analog pins for this
it is activated on a change of state only
