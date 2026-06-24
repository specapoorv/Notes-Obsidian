## Selection Sort
```python
def selection_sort(arr):
    n = len(arr)

    for i in range(n):
        min_index = i

        for j in range(i+1, n):
            if arr[j] < arr[min_index]:
                min_index = j

        arr[i], arr[min_index] = arr[min_index], arr[i]

    return arr


arr = [64, 25, 12, 22, 11]
print(selection_sort(arr))
```

## Insertion sort
### Iterative method
```python
def insertion_sort(arr):
    n = len(arr)
    for i in range(1, n):
        key = arr[i]
        j = i - 1
        
        while j >= 0 and arr[j] > key:
            arr[j + 1] = arr[j]
            j = j - 1

        arr[j + 1] = key

    return arr
```

lets walk through once
assume you have array here, you are trying to sort the 22 element
12, 25, 64, 22

key = 22, j = 2

64>22 so array becomes

12 25 64 64

me move pointer behind, j = 1

array becomes 12 25 25 64

now we dont enter while loop so j = 1 is replaced by key,

### Recursive method

## Merge Sort

```python
def merge_sort(arr):
    if len(arr) <= 1:
        return arr

    mid = len(arr) // 2

    left = merge_sort(arr[:mid])
    right = merge_sort(arr[mid:])

    return merge(left, right)


def merge(left, right):
    result = []
    i = 0
    j = 0

    while i < len(left) and j < len(right):

        if left[i] < right[j]:
            result.append(left[i])
            i += 1
        else:
            result.append(right[j])
            j += 1

    result.extend(left[i:])
    result.extend(right[j:])

    return result
```

so merging takes O(N) and we are dong recursion
so recurrence relation is 
T(n) = 2T(n/2) + O(n)

by Master theorem we can, it works for recurrences of this form
T(n) = aT(n/b) + f(n)
 
![[Pasted image 20260311060455.png]]
why number of levels logn?

because you divide by 2 until its equal to 1
so n/2^k = 1 -> k = $\log_{2}(n)$ 


with master theorem you have to do this
![[Pasted image 20260311060624.png]]

for merge sort, a = 2, b = 2
so log_b(a) = log_2(2) = 1

so the comparison is eqaual
![[Pasted image 20260311060729.png]]
![[Pasted image 20260311060742.png]]

another proof we can say is this
![[Pasted image 20260311060918.png]]

## Quick Sort
```python
def quick_sort(arr, l=0, r=len(arr)):
	if (r -l <= 1):
		return arr
	pivot, l, r = arr[l], l+1, l+1
	for i in range(l+1, r):
		if (l[i] > pivot):
			upper += 1
		else:
			l[i], l[lower] = l[lower], l[i]
			upper += 1
			lower += 1
	arr[l], arr[lower - 1] = arr[lower - 1], arr[l]
	lower = lower - 1 
	quick_sort(arr, l, lower)
	quick_sort(arr, lower, upper)
	
	return L
	
```




