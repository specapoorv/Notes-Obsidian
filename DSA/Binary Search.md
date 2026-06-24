core : list shoule be monotonic increasing or decreasing (sorted)

inary search is a type of searching algorithm which finds an item by repeatedly halving the search space

ti find index of element e, with a certain value

start with an array sorted

2 In each step: Pick the middle element of the array m and compare it to e. If element values are equal, then return index of m. If e is greater than m, then e must be in left subarray. If m is greater than e, then e must be in the right subarray.

3  Repeat those steps on new subarray.

target 76 (e)
![[Pasted image 20260222114241.png]]


## Implementation in cpp
```cpp
int binarySearch(vector<int,int> array, int target){
	int left = 0;
	int right = array.size() - 1
	while (left <= right) {
		int mid = left + (right - left) / 2
		if (arr[mid] == target)  
			return mid;  
		else if (arr[mid] < target)  
			left = mid + 1;  
		else  
			right = mid - 1;  
	}
	return -1; // not found
}
```

![[Pasted image 20260222114731.png]]

![[Pasted image 20260222114743.png]]


#### lower bound and upper bound 
lower bound is the first position where element >= target
![[Pasted image 20260222115634.png]]

![[Pasted image 20260222115651.png]]

Binary search basic python implementation (boilerplate is )

```python
def binary_search(arr, target):
    left = 0
    right = len(arr) - 1

    while left <= right:
        mid = left + (right - left) // 2   # avoids overflow (good practice)

        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1

    return -1   # target not found
```

