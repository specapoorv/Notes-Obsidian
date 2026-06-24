we can build a queue with highest priority at the end so to take it out time complexity is O(1) but building this array is O(nlogn) and inserting something is O(n)
because first we will have to make a binary heap 

# Binary heap
![[Pasted image 20250308132448.png]]
we will see binary heap
we will have to create a class that has its values etc but if its a complete binary tree we can just store it in array with this formula
![[Pasted image 20250308132658.png]]
![[Pasted image 20250308132726.png]]
### heap up
in this we will add an element to end of array check with parent is parent smaller swap and repeat to maintain heap
Time complexity = O(logn) 
because say heap height = h
total elements = 1 + 2 + 4 ... 2^h = 2^(h+1) - 1
n approx = 2^(h+1)
take log
$h \approx \log_{2}n - 1$ 
so in big O notaion h = O (log n)

to extract the root node we will have to make our structure again hence we first swap it with last node and then sift down that node
time complexity again = O (log n)

if we update any value again we have to sift up or down depending on if  new value is smaller or larger than its last value
time complexity = O(logn) if we have the index
but we also need to find the index of where to update and because of that we need to do O(n), say you need to find 30 in an array you will have to go at max n nodes to find 30

building the heap
first we have any random array, we'll traverse from last to find the array with children and sift down (not sifting up because then we have to sift up for full h height) and do again and again
![[Pasted image 20250308134716.png]]
for this we need to sift
![[Pasted image 20250308134822.png]]
each level has approx this much nodes
last level has 0 sift downs so 0 cost
n/4 level has atmost 1 sift down so their cost is 1 sift down
n/8 cost = 2 sift down

so ![[Pasted image 20250308134956.png]]
do some math and upper bound of this series is n so time complexity is O(n)

another method (bad)
is insert elements into binary heap from top until heap property violated and then sift up
so each element at most move h levels and h approx o(logn) where n is its index too

suppose n = 5 then h = 3 so 5th element might have to move 3 sift ups

worst case when all elements have to move h levels so for each i index
we add O(log i) 
hence less than n log(n) hence time complexity = O (n logn)

![[Pasted image 20250308140529.png]]
## heap sort
used when we want to extract the root and create an array kind of like from min heap to max heap so we will extract each node with T = O(logn)
and do for n nodes T = O(nlogn)

## Priority Queue
![[Pasted image 20250308140631.png]]
FIFO property of queue
![[Pasted image 20250308140740.png]]
enqueue = insert
dequeue = extract
peek = get_max
change priority = update
is empty is just checking length 
exactly similar to binary heap

note to remember the index and hence change priority with O (logn)
we need to have a structure to keep track of it
![[Pasted image 20250308141022.png]]
def build(self, list)

for index in range(len(list)):

#we traverse from last to find the first element that has child and heapifydown

child = 2*index + 1 #if left child exists doesnt matter if right exists or not

if child > len(list) - 1 #say 0 1 2 3 4 5, 2's child is 5 len = 6 and we dont want child > len - 1

pass

if child = len(list):
def heapify_down(self, index):

left_child = 2*index + 1

right_child = 2*index + 2

#left child obv smaller than right child

if index > 0:

if self.heap[index] < self.heap[left_child]:

pass

if self.heap[index] > self.heap[left_child] and self.heap[index] < self.heap[right_child]:

self.heap[index], self.heap[left_child] = self.heap[left_child], self.heap[index]

self.heapify_down(left_child)

if self.heap[index] > self.heap[left_child] and self.heap[index] > self.heap[right_child]:

self.heap[index], self.heap[right_child] = self.heap[right_child], self.heap[index]

#changed to right child so wwe will do sam for right child

self.heapify_down(right_child)




