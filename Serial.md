`if (Serial)` indicates weather or not the USB serial is open Returns Bool
`Serial.available(port)` returns the number of byte available for reading (max 64 = serial buffer size)
parameter = Serial Port
`availableForWrite()` the number of bytes available to writing in serial Buffer
`begin(speed, config)` sets the data rate in baud (config see doc)
`end()` ends communication and rx tx can be used as gpios
`find(target, length)` reads data from serial buffer until target is found target datatype = char only, returns Bool
`findUntil(target, terminal)` if founds terminal first returns False otw same as find, datatype = char only 
`flush()` waits until previous data is transmitted
`parseFloat()` returns the first valid floating point number
`parseInt()` returns first valid int like in abc : 123, def : 456 returns 123
`peek()` only peeks at char inside serial Buffer doesn't remove it from serial buffer
`read()` removes from serial buffer
`readBytes()` returns number of bytes in buffer
`readBytesUntil()` 

```#include <Wire.h>
#include <LiquidCrystal_I2C.h>
  
LiquidCrystal_I2C lcd(0x20, 16, 2);

void setup() {
  lcd.init();        // Initialize the LCD
  lcd.backlight();   // Turn on the backlight
  Serial.begin(9600);  // Start Serial communication for debugging
}

void loop() {
  String receivedData = "";  // Variable to store received data

  // Check if data is available
  while (Serial.available()) {
    char receivedChar = Serial.read();  // Read one byte at a time
    receivedData += receivedChar;  // Append to the string

    // Handle newline character to indicate end of message
    if (receivedChar == '\n') {
      break;  // Stop reading when newline is received
    }
  }

  // If a complete message has been received, display it on the LCD
  if (receivedData.length() > 0) {
    lcd.clear();  // Clear the previous content on the LCD
    lcd.setCursor(0, 0);  // Set cursor to the first line
    lcd.print(receivedData);  // Print the received data on the LCD
    
    // If the message is too long to fit on the first line, print the rest on the second line
    if (receivedData.length() > 16) {
      lcd.setCursor(0, 1);  // Move to the second line
      lcd.print(receivedData.substring(16));  // Print the rest of the message
    }
  }
}

```

```
int PWMPin = 5;
int InterruptPin = 2;
double lastTime = 0;
volatile unsigned long period;
volatile bool interruptFlag = false;

void setup() {
  pinMode(PWMPin, OUTPUT);
  pinMode(InterruptPin, INPUT);
  
  analogWrite(PWMPin, 200);
  attachInterrupt(digitalPinToInterrupt(InterruptPin), Freq, RISING);
  Serial.begin(9600);
}

void Freq() {
  
  double currentTime = micros();
  period = currentTime - lastTime;
  lastTime = currentTime;
  Serial.println("Interrupt Triggered!");
  interruptFlag = true;
  // noInterrupts();
  detachInterrupt(digitalPinToInterrupt(InterruptPin));
}
 

void loop() {
  if (interruptFlag) {
    // noInterrupts();
    interruptFlag = false;
    
    if (period > 0) {
      double Freq_Hz = 1000000.0 / period; 
      Serial.print("Frequency: ");
      Serial.println(Freq_Hz);
    }
    // delay(2000);
    attachInterrupt(digitalPinToInterrupt(InterruptPin), Freq, RISING);
	// interrupts();
  }
}
```

```int PWMPin = 3;
int InterruptPin = 2;
double lastTime = 0;
double currentTime = 0;
volatile unsigned long period;
volatile int count;
// volatile bool interruptFlag = false;

void setup() {
  pinMode(PWMPin, OUTPUT);
  pinMode(InterruptPin, INPUT);
  
  analogWrite(PWMPin, 127);
  attachInterrupt(digitalPinToInterrupt(InterruptPin), Freq, RISING);
  Serial.begin(9600);
}

void Freq() {
  count ++;
  currentTime = micros();
  //detachInterrupt(digitalPinToInterrupt(InterruptPin));
}
 

void loop() {
  int freq_count = count;
  count = 0;
  
  period = currentTime - lastTime;
  lastTime = currentTime;
    
    if (period > 0) {
      double Freq_Hz = 1000000.0*freq_count / period; 
      Serial.print("Frequency: ");
      Serial.println(Freq_Hz);
    
    // delay(2000);
   // attachInterrupt(digitalPinToInterrupt(InterruptPin), Freq, RISING);
	// interrupts();
  }
}
```