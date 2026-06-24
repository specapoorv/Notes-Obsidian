int TempPin = A3;
int ForcePin = A4;
int SoilPin = A5;

void setup() {
  pinMode(TempPin, INPUT);
  pinMode(ForcePin, INPUT);
  pinMode(SoilPin, INPUT);
  
  Serial.begin(9600);
}

void loop() {
  int temp = analogRead(TempPin);
  int force = analogRead(ForcePin);
  int soil = analogRead(SoilPin);
  
  
  float voltage = temp * (5.0 / 1023.0);
  int tempC = (voltage - 0.5) * 100;
  
  byte tempHigh = highByte(tempC); //first 8 bits
  byte tempLow = lowByte(tempC);
  
  byte forceHigh = highByte(force); //first 8 bits
  byte forceLow = lowByte(force);
  
  
  byte soilHigh = highByte(soil); //first 8 bits
  byte soilLow = lowByte(soil);
  
  

  Serial.write(tempHigh);
  Serial.write(tempLow);
  
  Serial.write(forceHigh);
  Serial.write(forceLow);
  
  Serial.write(soilHigh);
  Serial.write(forceLow);
  
  
  delay(1000);
}