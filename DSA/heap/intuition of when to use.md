suppose this problem

“You have N machines in a factory with some given electrical consumption (in a simple array). And you have decided to reduce the total consumption of your factory by half. So you did some research and you heard about these “magical” fans (I told you it would be wild, but bear with me). Their magic is that: you install one and, just like that, consumption of your machine if halved.

now if we just install 1 fans for all the machines then we will obv reduce by half

but we can be <= this half by putting our fans on high consumption machines

but a normal array wont give us max or min, that is o(n) search

thats where max heap comes in because then it will be o(1) then we will have to pop it and build it so o(logn)

or we can use priority queue 

>NOTE: to find an arbritrary node, heap/priority queue takes o(N) so use binary search tree instead

priority queue is not a data structure its an idea or abstraction

we can use heaps to make this, or we can also use heapsort to sort and give ourselves a priority queue

in an array which is heapified (maybe using heapq.heapify(arr))
parent = i
left child = 2i+1
right child = 2i+2 

```python
def heapify(heap_arr, heap_size, parent_index):
    # heap_size is just the size of your array (heap_arr).

    # We are sorting out a family of three, we want the max element to sit at the parent index
    max_family_idx = parent_index
    # Compute this parent's children index
    left_child_idx = 2 * parent_index + 1 
    right_child_idx = 2 * parent_index + 2
    
    # Find the maximum element in our "3-members" family. 
    # Since we are storing elements in an array, make sure that the children indices exist in the array (avoid out-of-bound issues) 
    if left_child_idx < heap_size and heap_arr[left_child_idx] > heap_arr[max_family_idx]:
     max_family_idx = left_child_idx
    if right_child_idx < heap_size and heap_arr[right_child_idx] > heap_arr[max_family_idx]: 
    max_family_idx = right_child_idx
    
    # If the parent was not the maximum value, swap the maximum and the parent indicies and fix the subtree rooted
    # at the node that used to hold the maximum value
    if max_family_idx != parent_index:
        heap_arr[max_family_idx], heap_arr[parent_index] = heap_arr[parent_index], heap_arr[max_family_idx] # Swap
        heapify(heap_arr, heap_size, max_family_idx) # Fix subtree - max_family_idx now holds the value that used to be at parent position

```