![[Pasted image 20250207141558.png]]
for single supply and dual supply
we have single dual and uad options that is 2 op amps inside 1 ic 
(study comparator)
voutput = A(V+ - V-), A is the gain and is infinity for ideal op-amp
V+ is non inverting input voltage 
##### Rule - 1
now V+ and V- should be same that is it op-amp will try everything to make them same
for that we will need to connect V output to V- (inverting) making a negative feedback loop
lets take an example

A = 1000, V- = 0 V+ = 5
that will make Voutput = 5000 but obviouslt its not going to be instantaneous it will make V- 0 to 5000 slowly and in that it will pass 5 volts too which will make Voutput again 0 and so it wont drive V- to change again
so it makes V- and V+ in equilibrium

##### Rule 2
there's going to be zero current in inputs 
###### Another note
Voutput is constrained by the V+ suplly and V- supply
![[Pasted image 20250207145059.png]]
now either V+ = 24 or something and V- = 0
or V+ = 12 and V- = -12
so V output could be only in range like 0 to 24 or -12 to 12
if it can go to -12 to 12 = *Rail to Rail Amplifier*

now in real life ofcourse the inputs voltage are not going to be same there's going to be some difference called *offset voltage*
and there's going tobe some current in inputs called *input bias current* 
and how quickly voltage goes from some value to Voutput = *slew rate*

*bandwidth* when we do for ac circuits there will be more slew rate and our op-amp can go beyong the range of bandwidth and hence wont be able to keep up with it

### Op-Amp Voltage Follower
in this Voutput is connected to Vnegative input 
what's the use of this?
basically when we have a supply with very high impedance because of which total current is very less and cant be provided to our load and voltage is also dropped on our load 

### Inverting and non inverting amplifier
if you have a higher voltage on your non inverting side then your output voltage is positive and if you have a higher voltage on the inverting side then your output is negative
thats because our output voltage is always connected to one of the other

Now lets see how to make this an amplifier
![[Signal_Inversion.webp]]
we'll add R1 and R2 and also put one of the inputs to ground (0) so now V- input = 0 too and since no current going through our op-amp inputs that means current is same (for Vin to balck dot and black dot to Vout)
Vin - 0/R1 = 0 - Vout/R2
Vout(R1) = - Vin(R1)
works both for dc and ac circuit
![[one-op-amp-two_resistors.webp]]
for Non Inverting  Vin just directly goes to non inverting input and again  black dot has voltage = Vin  and same current in both things
so again
Vin - 0/ R1 = Vout - Vin/R2
Vin(R2 + R1 )= Vout(R1)

### OP AMP integrator circuit
if we have a constant input voltage and plot graph with time then as time passes area under curve will increase and plotting that will give a line with slope
similarly if we have a cosine as input voltage then our output voltage(area under curve of cosine) will be a sine wave
![[Pasted image 20250207230220.png]]
again same thing
Vin - 0/ R = Cd(0-Vout)/dt
(Vin) = -RC d(Vout)/dt
lets integrate this with t on both sides
so $-\frac{\int V_{in}dt}{RC} = V_{out}$    
