now here another notion
we can write DT or Ct as convolution of a signal with an impulse signal 
this is because h(t) is just = 1 when t > tau
so when convolving its just multiplication with 1
![[Pasted image 20250228104325.png]]
like blurring an image we can convolve with point spread function which is just a 3d impulse response
![[Pasted image 20250228104510.png]]
if we put an input like x = cos wt in a linear time invariant system then
output frequency remains same amplitude or different phase angle may occur

![[Pasted image 20250228155252.png]]
![[Pasted image 20250228155341.png]]
here solving this we get ![[Pasted image 20250228231639.png]]
which is the eigen value of e^st
so all complex functions are eigen values of LTI systems
![[Pasted image 20250228232155.png]]
![[Pasted image 20250228232211.png]]
obv here s = 2j so 1/(2J - (-2))
so magnitude is 1/2root(2)
and since its in denominator phase angle is in negative
![[Pasted image 20250228232353.png]]
![[Pasted image 20250228232548.png]]
H(-jwo) is complex conjugate of H(jwo)
so cos went in cos came out but with different amplitude and different phase
![[Pasted image 20250228232829.png]]
say z = -2 and for very low frequency s = jw = 0 
so we get magnitude and angle
now we increase or decrease frequency to get right 2 graphs
(obv negative frequencies doesnt exist its there to create cos and sin)
![[Pasted image 20250228233129.png]]
here say z1 = -2, p1 = -3 then z1 is inc the angle and p1 is decreasing the angle
magnitude is just like ratio



