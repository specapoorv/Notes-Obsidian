# Question 1
## 1
an astable multivibrator is a circuit that has no stable stat that is it continuously switches between 2 unstable state, thereby generating a square or rectangular wave output 
When implemented using a 555 timer IC, it operates without any external trigger signal.

working principle = the charging and discharging of capacitr c1 through- two resistors (R1 and R2) cause the output to toggle between HIGH and LOW
While charging through **R1 + R2**, the output is HIG
While discharging through **R2**, the output is LOW
his creates a **periodic waveform** suitable for blinking LEds  pwm etc 

## 2
to control a motor using rectangular waveform from 555 timer, a driver is needed fistly to give the current then we put 555 timer in astable mode for pwm signal 

image here

555 timer output is connected to gate of mosfet, which atcs as a switch depending on pwm signal 

## 3
generating rectangular wave cycle with variable duty cycle, we can replace the R2 resistor in 555 astable circuit then we can adjsut how long the output stays high vs low 
- **Frequency:**
    
     $f = \frac{1.44}{(R1 + 2 \cdot R2) \cdot C1}​$
- **Duty Cycle (D):**
    
    $D = \frac{R1 + R2}{R1 + 2 \cdot R2}​$

