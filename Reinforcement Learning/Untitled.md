**_π_** can be a deterministic policy which output the exact action to be taken (move the joystick left or right). **_π_** can be **a stochastic policy** also which outputs the possibility of an action that it may take

![[Pasted image 20250327183339.png]]
![[Pasted image 20250327183630.png]]
![[Pasted image 20250327210546.png]]
here we have high variance in J because Gt itself varies a lot which results in instability in training and makes it slow and inefficient

![[Pasted image 20250327230948.png]]
to reduce variance we can also use baseline methods without introudicng bias
![[Pasted image 20250328002557.png]]
![[Pasted image 20250328002655.png]]
![[Pasted image 20250328003101.png]]
![[Pasted image 20250328125712.png]]
![[Pasted image 20250328145947.png]]
although no contribution to expectation but in estimation it contributes and lowers variance
