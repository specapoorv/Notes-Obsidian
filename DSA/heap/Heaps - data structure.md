a heap is a binary tree with two special properties: it must have all of its nodes in specific order and its shape must be complete

basically heap = binary tree with more rules
rule 1 : it should be complete binary tree
![[Pasted image 20260219212729.png]]
rule 2 : it can be min heap(children value is greater) or max heap(children value is lesser)

First, we can always have duplicate values in a heap — there’s no restriction against that. Second, a heap doesn’t follow [the rules of a binary search tree](https://medium.com/basecs/leaf-it-up-to-binary-trees-11001aaf746d); unlike binary search trees, the left node does _not_ have to be smaller than the right node


now to add and delete stuff in heap (basically how to use it)

![[Pasted image 20260219213033.png]]
![[Pasted image 20260219213051.png]]
![[Pasted image 20260219213336.png]]

# heap implementation in cpp
```cpp
#include <vector>
using namespace std;

class MinHeap {
private:
    vector<int> heap;

    void heapifyUp(int index); // internal helper functions, no need to expose them in public
    void heapifyDown(int index);

public:
    MinHeap() {}

    void insert(int value);
    int extractMin();
    int peek();
    bool empty();
};

```

this is just the strcture
heres the individual functions 
btw since we are defining the functions later not in class we have to use the scope resolution operator (::)


heapify up and down are simple
given an index to heapify up / down
check its parent (with the formula) and just use swap method 
now `swap` works like this
int temp = a;
a = b;
b = temp;

it comes from std library so make sure to do using namespace std; above

so only value changes, memory address of variables remain same

and then change the index so that while loop will work

```cpp
void MinHeap::heapifyUp(int index) {
    while (index > 0) {
        int parent = (index - 1) / 2;

        if (heap[parent] > heap[index]) {
            swap(heap[parent], heap[index]);
            index = parent;
        } else {
            break;
        }
    }
}

```


this might look lil complex

it is just getting the two children
we check both left and right and make sure they exist (by using size) then correct the smallest variable its like pointer in list

```cpp

void MinHeap::heapifyDown(int index) {
    int size = heap.size();

    while (true) {
        int left = 2 * index + 1;
        int right = 2 * index + 2;
        int smallest = index;

        if (left < size && heap[left] < heap[smallest])
            smallest = left;

        if (right < size && heap[right] < heap[smallest])
            smallest = right;

        if (smallest != index) {
            swap(heap[index], heap[smallest]);
            index = smallest;
        } else {
            break;
        }
    }
}


```

```cpp
void insert(int value) {
        heap.push_back(value);
        heapifyUp(heap.size() - 1);
    }
```
push_back is basically append, heap.size() is len() so we have to do -1 because zero indexing

```cpp
  int extractMin() {
        if (heap.empty()) {
            cout << "Heap is empty\n";
            return -1;
        }

        int root = heap[0];

        heap[0] = heap.back();
        heap.pop_back();

        if (!heap.empty())
            heapifyDown(0);

        return root;
    }
```
instead of directly deleting heap[0] we first put the last element in the array to the root postion (top of heap)

then simply do heap.pop_back() to remove the last element which is now the original root element

then just heapify down the root element to fix everything

![[Pasted image 20260220193442.png]]

# heap Implementation in Python

```python
class MinHeap:
    def __init__(self):
        self.heap = []

    # ----- Helper functions -----
    
    ## logic is just keep checking parent and keep swapping
    def heapify_up(self, index):
        while index > 0:
            parent = (index - 1) // 2
            if self.heap[parent] > self.heap[index]:
                # swap
                self.heap[parent], self.heap[index] = self.heap[index], self.heap[parent]
                index = parent
            else:
                break

	## logic is calculate left, right children, check both and put smallest as a pointer on the smaller one, then swap with smallest
	## size is important to know if left and right exists
    def heapify_down(self, index):
        size = len(self.heap)

        while True:
            left = 2 * index + 1
            right = 2 * index + 2
            smallest = index

            if left < size and self.heap[left] < self.heap[smallest]:
                smallest = left

            if right < size and self.heap[right] < self.heap[smallest]:
                smallest = right

            if smallest != index:
                self.heap[index], self.heap[smallest] = self.heap[smallest], self.heap[index]
                index = smallest
            else:
                break

    # ----- Public functions -----
    def insert(self, value):
        self.heap.append(value)
        self.heapify_up(len(self.heap) - 1)

    def extract_min(self):
        if not self.heap:
            print("Heap is empty")
            return -1

        root = self.heap[0]

        # Move last element to root
        self.heap[0] = self.heap[-1]
        self.heap.pop()

        if self.heap:
            self.heapify_down(0)

        return root

    def peek(self):
        if not self.heap:
            print("Heap is empty")
            return -1
        return self.heap[0]

    def empty(self):
        return len(self.heap) == 0
```


imp:
heapify up is used when we add an element o(logn)
heapify down is used when we delete or extract an element = o(1) + o(logn) = o(logn)

we do this when removing
Replace root with last → [5, 3, 8, 10]
now the 0th index we sift down or heapify down


### library usage
![[python basics while doing dsa#heap & priority queue]]

in library heapq
heappush uses heapify up
heappop uses heapify down

heapify() uses heapify down -> o(n) not o(nlogn)

so heapify is not like we heappush again and again, its an optimised version using heapify down
why?
obv heappify down takes more time if node is at top and vice versa for heapify up

now theres only one node at the top so average heapify down is better

so we have an arr, you start from last element and sift down, coming forward

now theres some calculation of how it becomes o(n) but the intiuition is that only

https://stackoverflow.com/questions/9755721/how-can-building-a-heap-be-on-time-complexity#:~:text=How%20do%20we%20prove%20the%20sum%20for%20the%20siftDown%20approach%20is%20indeed%20O(n)%3F
just read this instead of asking AI very good explanation

**very imp** building a heap is o(n) but heap sort requires o(nlogn)
because in heap sort we first call building heap or heapify once = o(n) then we repeatedly extract n elements = o(nlogn)

because the final complexity is dominated by extracting elements

final complexity = o(n) + o(nlogn) = o(nlogn)

