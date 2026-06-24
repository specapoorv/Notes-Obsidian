now if there was only one integer that was duplicated = 2 times we could do XOR

A^B^B = A
and 
A^0 = A

so we will have full array all the elements xored
and then we xor numbers from 1 to 4 (say)

then it will nuke everything except the duplicate
XOR(nums) = 1 ^ 3 ^ 4 ^ 2 ^ 2
XOR(1..4) = 1 ^ 2 ^ 3 ^ 4

Everything cancels → result = 2


what if this is the question instead
![[Pasted image 20260329190307.png]]

one way is simply to create a hash map or hash set 


