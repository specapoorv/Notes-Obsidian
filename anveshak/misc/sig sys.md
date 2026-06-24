![[Pasted image 20250228012350.png]]
system starts at rest = all the delays turn out ot be zero
that triangle is the inverted input 
so first input is 1 at time = 0

![[Pasted image 20250228012531.png]]
now obv inverter makes it -1 but delay stopis it there and gives 0 instead 
which adds with 1 and makes 1 = y at t=0 (graph wrong)
then next clock, delay allows -1  but x(n) is now 0 so output = -1 
again clock, delay allows 0 now and again 0 from input so y = 0 so on
![[Pasted image 20250228012814.png]]
correct graph

so using this block diagram we can represent whole signals by just one block

![[Pasted image 20250228013121.png]]
![[Pasted image 20250228013153.png]]
that triangle and delay we can substitue using symbols R,
triangle will be -1 and delay will be R
and we can make an equivalent block diagram too
![[Pasted image 20250228013418.png]]
now we can make this new block diagram only when starts from rest i.e inital delay gives 0 if it gives some other value then there might be no number to represent same thing in bottom diagram

in a nutshell , y = x - 2Rx + R^2 x 
is actually start with X substract 2 times right shifted X (what we draw earlier)
and then add double shifted version of X
![[Pasted image 20250228014120.png]]

### properties
basic alegabra properties
![[Pasted image 20250228014221.png]]
![[Pasted image 20250228014233.png]]

##### Accumulator
it depends on output 
![[Pasted image 20250228020112.png]]
so we can write like this also 
![[Pasted image 20250228020151.png]]
and this is obv true because
wkt (1-R)Y1 = X1
so Y1 = (1/1-R)X1
and if we divide 1 by 1-r through long division we get 1 + R + R^2 so on


### geometric growth poles
![[Pasted image 20250228021445.png]]
