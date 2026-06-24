
```
int pulseCount = 0;

long lastTime = 0;

  

const int ENCA = 32;

const int ENCB = 33;

const int PWM = 22;

const int IN1 = 23;

const int IN2 = 21;

float degree;

  

const int ppr = 20000; //22261

volatile int dirFlag = 0;

  

const int dirCWPin = 14;

const int dirCCWPin = 13;

bool cwPressed;

bool ccwPressed;

  

void setup() {

Serial.begin(115200);

pinMode(ENCA, INPUT_PULLUP);

pinMode(ENCB, INPUT_PULLUP);

  

pinMode(PWM, OUTPUT);

pinMode(IN1, OUTPUT);

pinMode(IN2, OUTPUT);

pinMode(dirCWPin, INPUT);

pinMode(dirCCWPin, INPUT);

analogWrite(PWM, 128);

attachInterrupt(digitalPinToInterrupt(ENCA), countPulse, RISING);

lastTime = millis();

}

  

void loop() {

unsigned long currentTime = millis();

cwPressed = digitalRead(dirCWPin);

ccwPressed = digitalRead(dirCCWPin);

  

if (cwPressed && !ccwPressed && dirFlag == 0) {

digitalWrite(IN1, HIGH);

digitalWrite(IN2, LOW);

Serial.println("clockwise button pressed");

} else if (!cwPressed && ccwPressed && dirFlag == 1) {

digitalWrite(IN1, LOW);

digitalWrite(IN2, HIGH);

Serial.println("counter-clockwise button pressed");

  

} else {

digitalWrite(IN1, LOW);

digitalWrite(IN2, LOW);

Serial.println("no button pressed");

  

}

  

//Serial.println("RPM: ");

//Serial.println(rpm);

degree = pulseCount * 360 / ppr;

if (degree < 0)

{

degree = 360-abs(degree);

}

  

Serial.println(degree);

  

if (abs(pulseCount) > ppr) {

pulseCount = 0;

}

lastTime = currentTime;

}

  
  

void countPulse() {

if (digitalRead(ENCB) == LOW){

dirFlag = 0; //flag = 0 means clockwise

pulseCount++;

  

}

else {

dirFlag = 1;

pulseCount--;

}

}
```