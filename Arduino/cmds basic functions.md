`digitalRead()` ; returns bool High or Low
`digitalWrite()`; writes High or Low

pinMode() tells input or output, input with pullup or not

constrain(x, a, b); constrain x limit [a, b] 
`map(x, from low, from high, to low, to high)` returns long mapped value
pow() for power

highByte() and lowByte() extracts the high order byte of a word leftmost and lower order rightmost

analogRead() reads the analog value and defalults resolution to 10 even with highr order ADC
analogReadResolution(resolution) we can put our preferred resolution if we dont have higher order ADC it adds 0's padding
same for analogWrite() and analogWriteResolution()
analogReference() configures the reference voltage for input *see doc*

attachInterrupt() and detachInterrupt() for interrupts
see Interrupts() and noInterrupts()

pulseIn(pin, value, timeout) reads a pulse and returns its lifetime , timout is optional - waits for specific time for pulse to change 

*SPI Library* check again in detail
	#include <spi.h>
	SPI.begin() initialises the spi bus by setting clock mosi low and ss High etc
	SPI.beginTransaction(mysettings) we can choose settings using SPI.settings
	similarly? SPI.end and SPI.endTransaction()

*Print Class* is an abstract base class that many classes uses
it has write() #check this
print(data, datatype) prints in serial Port according to its datatype in ASCII
