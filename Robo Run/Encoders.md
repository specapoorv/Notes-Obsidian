it measures how much motor has rotated and gives a feedback of how much we have moved or what the speed is, if its moving acw or cw ans so it can build a mindmap of maze
two types - 
- optical 
- magnetic

![[Pasted image 20241209114907.png]]
c1 and c2 are pins for encoders this is a n20 motor with encoder inbuilt (500rs) 
c1/channel 1 and channel 2 are to be connected to io pins
![[Pasted image 20241210100816.png]]
https://youtu.be/dTGITLnYAY0?feature=shared based on this video
our encoder will work like this - 
if Motor moving Clockwise then output 1 or A triggers first then B vice versa for Anti Clock Wise
![[Pasted image 20241210170957.png]]
as trigger happens faster we ca measure velocity
and acceleration
![[Pasted image 20250313202613.png]]
it has 2 hall elements it detects the magnetic field and converts it into electrical signals
![[Pasted image 20250313202800.png]]
Bx and By are component of magnetic field since its changing due to ration
now this analog signal is converted into digital signal
like in above picture
we can compute speed by 2 methods
##### speed by how many times encoder triggered during a time interval
![[Pasted image 20250313202957.png]]
##### speed by measuring time per count
![[Pasted image 20250313203039.png]]
we will see how much time for 1 count then convert into how much counts per second

lets see the issues that happens due to this![[Pasted image 20250313203039.png]]
![[Pasted image 20250313203223.png]]
graph of speed counts per second vs time for method 1
we can see its discrete because encoder measures dicretely

![[Pasted image 20250313203445.png]]
red line is method 2 
obv its much smoother but it causes other issues
![[Pasted image 20250313203557.png]]
encoder measures like this say 64 counts per rotation

we need to filter for method 1
![[Pasted image 20250313203654.png]]
this is frequency graph for method 1
so we will just apply low pass filter
![[Pasted image 20250313203738.png]]


## PID control
we must have the current speed v and the expected speed vi
we will calculate the error of both 
e = vi - v
more the error increase it more 
if negative it will decrease more

u = kp e (only taking proportional)
![[Pasted image 20250313204145.png]]
we will the apply pwm value as u to decrease error
more the kp it will overshoot and undershoot

we can add integral 
ki integration (edt)
to remove steady state error
if the error becomes sufficiently small control effect reduces hence steady state
integral sums up error of previous whole time and add that

derivative term
predicts the future error trend and add a damping effect to prevent overshooting
system may overshoot and osciallate z

