## Merge sort

![[Pasted image 20260217082021.png]]
divide and conquer strategy

first you divide the whole list half recursively until only single lements are left

now merge in sorted order 
like see 7 and 3
you merge them into 3, 7

then combine 3,7 and 2,16 compare elements one by one and sort

core of merging is 2 pointers
A = [3,8]
B = [2,5]

## Quick Sort
merge sort is inherently recursive and needs extra storage

during merging, left elements need to move into the right side 

consider = [0,2,4,6,1,3,5,9]
if we can divide such that everything on left is smaller on right, then no need to merge

suppose the median of List is m
move all values <= m to left half

but how will you find median ? by sorting the list
if we can find the median somehow peak

but otherwise we just use something called pivot 
which is just random element ususally the first element of list 
![[Pasted image 20260217084857.png]]

now we also use 2 pointers to mark the end of upper and lower segments



