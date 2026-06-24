what is a **symbol**
Lets use a simple, contrived example.

Say you have a serial data link running at 1 MHz, with a serial data line and an accompanying 1 MHz clock. If the encoding scheme for the data is simple binary, 1 or 0, then the data rate of that interface is 1 Mbps. You send 1 bit of information in every clock cycle.

Now let's say your interface can support 4 voltage levels. Call these 4 voltage levels V0, V1, V2, and V3. You then can use an encoder to map 2 consecutive bits into the 4 voltage levels, maybe as shown below:

00 = V0
01 = V1
10 = V2
11 = V3

Now, since you can send one of 4 voltage levels with each clock period, and each voltage levels is mapped to 2 bits, you have doubled the bit rate of your interface, to 2 Mbps, but using the same 1 MHz signally rate.

The complication comes in that the receiver has to be able to distinguish 4 voltage levels, instead of 2. If the data channel is noisy, the receiver may not be able to do this effectively. This is where SNR, or Signal to Noise Ration that Tony Stewart mentioned comes in.

So the 4 voltage levels, which carry 2 bits of information, is now called a **symbol**. What I have just described is called PAM4

This process can be expanded using more voltage levels, and also by using the phase of the signal, which allows each symbol to carry more bits (4, 8, 16) etc.


now in PHY layer of zigbee we cant **modify bits per symbol** in zigbee its 2 bits per symbol which is mapped to a 32 **chip** sequence 

now a chip is **one spreading element** 
Instead of:
Bit 1 → [HIGH]
Bit 0 → [LOW]

We do:
Bit 1 → [+1, -1, +1, +1, -1, +1, -1, -1]   (8 chips)
Bit 0 → [-1, +1, -1, -1, +1, -1, +1, +1]

| Symbol (2 bits) | Chip Sequence (32 bits)          |
| --------------- | -------------------------------- |
| 00              | 11011001110000110101001000101110 |
| 01              | 11101101100111000011010100100010 |
| ...             | ...                              |

so we have spread one bit over many chips = DSSS
So Zigbee transmits **62,500 symbols/sec**, each expanded into **32 chips**

giving a **chip rate = 2,000,000 chips/sec (2 Mchips/s)**.
that is each bit of the chip sequence we saw takes 0.5 micro second duration and 32 chips(1 bit in the chip sequence) forms 1 symbol
so 1 symbol duration is 32 * 0.5 micros second


then comes OQPSK modulation 
this is what means by offset : 
Chip stream: +1 -1 +1 +1 -1 ...
I channel:    +1    +1    -1 ...
Q channel:       -1    +1    ...

and +1 means 90 degree phase and -1 means -90 degree phase so each sine wave phase changes depending on phase and the wave is formed basically 

lets step back
We have **digital bits** (0s and 1s).  
We want to transmit them **as a continuous wave** that travels through air.

So we take a **carrier wave**, like:
sin⁡(2πfct)

and somehow encode bits onto it — by changing its **amplitude**, **frequency**, or **phase**.

That’s all modulation is. (see youtube for more )

see this is BPSK

|Bit|Phase|Wave|
|---|---|---|
|0|0°|( \sin(2\pi f_c t) )|
|1|180°|( \sin(2\pi f_c t + \pi) = -\sin(2\pi f_c t) )|
but can we send 2 bits at a time?

| 2 bits | Phase |
| ------ | ----- |
| 00     | 45°   |
| 01     | 135°  |
| 11     | 225°  |
| 10     | 315°  |

ok we can change phase and cool but how do you change phase of our carrier wave ??

to represent those 4 phases cleanly, engineers realized you can split the signal into **two perpendicular waves**:

1. One cosine wave → called **In-phase component (I)**
    
    cos⁡(2πfct)
1. One sine wave (90° shifted) → called **Quadrature component (Q)**
    
    sin⁡(2πfct)

Then we can scale (amplify) each of these by different amounts to pick our phase angle.

The final signal is:
![[Pasted image 20251103153359.png]]
Now, the _I_ and _Q_ values (numbers you choose) decide which direction (phase) the combined wave points to.

|Bits|I|Q|Phase|
|---|---|---|---|
|00|+1|+1|45°|
|01|-1|+1|135°|
|11|-1|-1|225°|
|10|+1|-1|315°|

what O-QPSK does is 
O-QPSK = Offset QPSK  
→ the Q channel (the sine one) is **delayed by half a chip** relative to the I channel.  
→ this avoids phase jumps of 180° (smooth transitions).  
→ makes the waveform easier for cheap radios to demodulate.


now what is **samples per chip**? 
The **signal time duration** that represents a specific **bit** (or group of bits, depending on the modulation scheme) is indeed related to the **sampling rate**

**Samples per chip** is the number of **discrete time samples** you take to represent each chip

it gives the time resolution for how the waveform is represented in digital simulatons

so basically each chip takes 0.5 microsecond right we sample 4 times that chip in that duration

### **Pulse Shaping Filters**

- After modulation, the signal passes through a **pulse shaping filter** (e.g., **raised cosine** or **half-sine filter**) to control the **bandwidth** and reduce **out-of-band emissions**.
    
- **Adjustable Parameters**:
    
    - **Filter type**: Raised cosine or half-sine (depending on the frequency band and specific PHY configuration).
    - **Roll-off factor**: Controls the bandwidth of the filter. Typical values are between 0.2 and 0.5.

You want models robust to unseen conditions. Use this plan
- **Core clean set**: Zigbee-only, varied SNRs, fading, 10k samples.
- **Interference sets**:
    - Zigbee + Wi-Fi (co-channel): 10k samples
    - Zigbee + Wi-Fi (adjacent): 10k
    - Zigbee + BLE: 10k
    - Zigbee + Mixed (Wi-Fi + BLE + FHSS): 10k 
    - Zigbee + Microwave/noise spikes: 5k
        
- **Holdout environments**: reserve an entire _environment_ (set of SIR/fading seeds) for test to simulate new room/hardware.
- **Label metadata**: SNR, SIR, interferer type(s), packet start index, channel, seed.
    

Don’t produce only one SIR or one city — randomize _everything_. Aim for **100k–200k** total examples if you can; fewer is okay if you broaden per-example variability




_use pulse shaping filter matlab has that toolbox in it_
figure out ble and zigbee uses which pulse shaping filter
fading can also be done in matlab


very very good example and kinda of a guide they did it for 5g wlan lte but its similar
https://in.mathworks.com/help/comm/ug/spectrum-sensing-with-deep-learning-to-identify-5g-and-lte-signals.html



![[Pasted image 20251103202211.png]]

they kinda overlap like this

Zigbee
11: 2.405 GHz
12: 2.410 GHz
13: 2.415 GHz
14: 2.420 GHz
15: 2.425 GHz
16: 2.430 GHz
17: 2.435 GHz
18: 2.440 GHz
19: 2.445 GHz
20: 2.450 GHz
21: 2.455 GHz
22: 2.460 GHz
23: 2.465 GHz
24: 2.470 GHz
25: 2.475 GHz
26: 2.480 GHz


![[Pasted image 20251108193321.png]]

then after pulse shaping 

![[Pasted image 20251108193347.png]]
https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=10566901



![[Pasted image 20251109023706.png]]
