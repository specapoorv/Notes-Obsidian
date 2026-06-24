******# duplicate
```cpp
class Solution {
public:
    bool hasDuplicate(vector<int>& nums) {
        unordered_set<int> seen;
        for (int num : nums) {
            if (seen.count(num)) {
                return true;
            }
            seen.insert(num);
        }
        return false;
    }
};
```
(by the way 
// empty the set  
s.clear();)
```cpp
#include <unordered_set>
#include <iostream>
using namespace std;

int main() {
    unordered_set<int> s = {1, 2, 3, 4, 5};

    cout << "Number of elements: " << s.size() << endl; // 5
}

```
even better we can just put the list or vector into hash set 
if it has duplicate then size will be bigger of vector than hash set 
because hash set will remove duplicates

```cpp
class Solution {
public:
    bool hasDuplicate(vector<int>& nums) {
        return unordered_set<int>(nums.begin(), nums.end()).size() < nums.size();
    }
};
```

to make a hash set from vector do this
`unordered_set<int>(nums.begin(), nums.end())`

# is anagram
to find if the given 2 strings are anagram or not

soln1 make a frequency vector of both strings, basically character count vector and then just compare it 

soln2 is to make a hash table (dict in python) ()
of both the strings with key as char and count as values
and just compare if both have values correctly or not 

```python

```

in python to make freq vector you can do
`freq = [0]* 26
in cpp
`#include <vector>
`vector<int> freq(26,0);

updating a list value in python
freq[i] += 1

in cpp
freq[i]++;

to compare two list, each element individually 
in python you have to loop and check but in cpp
you can just do freq_s == freq_t


in python hashmap is dict
in cpp 
`#include <unordered_map>`
`unordered_map<char, int> mp;`
(key first)

to check if a key exists
we do `if key in map:`
in cpp `if (mp.count(key))`
we can also do, `if(mp.find(key) != mp.end())`

example
```cpp
#include <unordered_map>
#include <iostream>
using namespace std;

int main() {
    unordered_map<char, int> freq;

    string s = "apple";

    for (char c : s) {
        freq[c]++;
    }

    cout << freq['p'];  // prints 2
}
```

# 2 sum
```python
class Solution:
	def twoSum(self, nums: List[int], target: int) -> List[int]:
	hash = {}
	for index, num in enumerate(nums):
		complement = target - num
		if complement in hash:
			return [hash[complement], index]
		hash[num] = index
```
``
```cpp
class Solution {
public:
    vector<int> twoSum(vector<int>& nums, int target) {
       unordered_map<int, int> hash;
       for (int i=0; i<nums.size(); ++i) {
        int complement = target - nums[i];
        if (hash.count(complement)) {
            return {hash[complement], i};
        }
        hash[nums[i]] = i;
       }
        
    }
};
```

![[Pasted image 20260219195511.png]]


# Medium - Top k frequent elements

```cpp
#include <bits/stdc++.h>
using namespace std;

struct Node {
    int element;
    int frequency;
};


class Heap {
private:
    vector<Node> heap;

    void heapifyUp(int index) {
        while (index > 0) {
            int parent = (index - 1)  / 2;
            if (heap[parent].frequency > heap[index].frequency) {
                swap(heap[parent], heap[index]);
                index = parent;
            }
            else break;  
        }    
    }

    void heapifyDown(int index) {
        int size = heap.size();
        while (true) {
            int left = 2*index + 1;
            int right =  2*index + 2;
            int smallest = index;
        
            if (left < size && heap[left].frequency < heap[smallest].frequency) {
                smallest = left;
            }
            if (right < size && heap[right].frequency < heap[smallest].frequency) {
                smallest = right;
            }
            if (smallest!=index) {
                swap(heap[smallest], heap[index]);
                index = smallest;
            } else break;
        } 
    }

public:
    void insert(Node node){
        heap.push_back(node);
        heapifyUp(heap.size() - 1);
    }

    Node extract() {
        Node root = heap[0];
        swap(heap[0], heap.back());
        heap.pop_back();

        if (!heap.empty()) heapifyDown(0);

        return root;
    }

    Node peek(){
        Node root = heap[0];
        return root;
    }

    int size(){
        return heap.size();
    }

};


class Solution {qt-online-installer-linux-x64-4.10.0
public:
    vector<int> topKFrequent(vector<int>& nums, int k) {
        unordered_map<int, int> count;
        for (int i=0; i<nums.size(); i++) {
            count[nums[i]]++;
        }

        Heap heap;
        
        for (auto i : count){
            Node node;
            node.element = i.first;
            node.frequency = i.second;

            if (heap.size()<k){
                heap.insert(node);
            } else {
                if (node.frequency > heap.peek().frequency){
                    heap.extract();
                    heap.insert(node);
                }
            }
        }

        vector<int> result;
        while (heap.size() > 0) {
            result.push_back(heap.extract().element);
        }

        return result;

    }
};

```


i guess its better you go through on neetcode only 

important was so building a min heap that was the only requirement 


the other method is using bucket sort basically you just create the same hashmap we were ceating above then just use bucekt sort to put each element in its bucket, based on the frequency 

then loop through all the buckets starting from n frequency bucket until you reach the top k elements



# encode & decode string
```cpp
class Solution {
public:

    string encode(vector<string>& strs) {
        string encoded_str;
        encoded_str.reserve(100000);  // see cpp basics while doing dsa string part
        for (string &str : strs) {
            encoded_str += to_string(str.size());
            encoded_str += '#';
            encoded_str += str;
        }

        return encoded_str;
    }

    vector<string> decode(string s) {
        vector<string> strs;
        string temp_str;
        string len;
        string str;

        for (int i=0; i<s.size(); ++i){
            if (s[i] == '#'){
                int len_i = stoi(len);
                len = "";
                str = s.substr(i + 1, len_i);
                strs.push_back(str);
                i = i + len_i;
                continue;
            }
            len += s[i];
        }
        return strs;
    }
};

```

isntead of some delimiter like # only this is much better because then we have length and can simply use this information

very important that we dont assue length will be of single digit thats why 
first length then the delimiter

so that we know when to stop thats  why this bullshit


# product of array except self


# valid sudoku
![[Pasted image 20260221032153.png]]
now its important that the box 2 has col 1 and not row 1

even though if you think by iterating 
![[Pasted image 20260221032246.png]]
you might think ok for i =0 and j =5 that goes in second block so row was changed no
only columns changed thats why box index logic remains this 

```cpp
class Solution {
public:
    bool isValidSudoku(vector<vector<char>>& board) {
        vector<vector<int>> row(9, vector<int>(9, 0));
        vector<vector<int>> col(9, vector<int>(9, 0));
        vector<vector<int>> box(9, vector<int>(9, 0));

        for(int i=0; i<board.size(); ++i){
            for(int j=0; j<board[i].size(); ++j) {
                if (board[i][j] == '.') continue;
                int digit = board[i][j] - '1';
                if (row[i][digit]){ return false;}
                row[i][digit]++;
                if (col[j][digit]){ return false;}
                col[j][digit]++;

                int row_div = i / 3;
                int col_div = j / 3;
                int box_index = 3*row_div + col_div;

                if (box[box_index][digit]){ return false;}
                box[box_index][digit]++;    

            }
        }
        return true;                         

    }
};

```

we could have done with hashmaps as well but this is better


# 2 pointers
![[Pasted image 20260222112806.png]]

2 pointers only work when array is sorted, like when moving the pointer atleast there should be some predictable behaviour 

moving the pointer should always be based on some formula or something

there is always an invariant, something that remains true during the loop 

## Palindrome
```cpp
class Solution {
public:
    bool isPalindrome(string s) {
        int l = 0;
        int r = s.length() - 1;

        while(l < r) {
            while(l<r && !alphaNum(s[l])) l++;
            while(r>l && !alphaNum(s[r])) r--;

            if (tolower(s[l]) != tolower(s[r])) return false;
            l++;
            r--;
        }
        return true;


    }
        bool alphaNum(char c) {
            return (c >= 'A' && c <= 'Z' ||
                    c >= 'a' && c <= 'z' ||
                    c >= '0' && c <= '9');
        }
};

```

cpp doesnt have alphaNum bullshit so we have to write like this 
basic structure of 2 pointers is

first define 2 index one from left one from right 
then a while loop and in that do the logic 

## 2 sum
standard question, maintain 2 pointers one from left one from right move based on sum if sum is less move left one, you got the point

works if array is sorted 

other way (if array was not sorted) we can maintain a hashmap and store the key-value pair as the element-complement, if complement already seen return otherwise store in hashmap

another way the most efficient time complexity way is binary search 
but its not the most efficient space complexity way(that is 2 pointers)




# sliding window maximum 
with heap solution you only remove through lazy deletion that is if it comes on top and out of sliding window then remove it 


# min in rotated sorted array

```python
# find error in this code

class Solution:
    def findMin(self, nums: List[int]) -> int:
        l, r = 0, len(nums) - 1
        min = float('inf')
        while l<=r:
            mid = l + (r-l) // 2
            if nums[l]<=nums[r]: #imp its <= not <
                #already sorted
                return nums[l]
            
            if nums[mid] < min:
                min = nums[mid]

            if nums[mid] >nums[l]:
                #check right
                l = mid+1
                
            elif nums[mid]<nums[l]:
                r = mid-1
        return min

            

            
```

problems are 
no need of min fck that shit
just return nums[l] always, and put r = mid not r = mid - 1

and most important, check with nums[r] not nums[l]

## merging 2 linked list
```python
class Solution:
    def mergeTwoLists(self, list1, list2):
        dummy = ListNode()
        curr = dummy

        l, r = list1, list2

        while l and r:
            if l.val < r.val:
                curr.next = l
                l = l.next
            else:
                curr.next = r
                r = r.next
            
            curr = curr.next

        # Attach remaining
        curr.next = l if l else r

        return dummy.next
```

what i did 
```python
# Definition for singly-linked list.
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next

class Solution:
    def mergeTwoLists(self, list1: Optional[ListNode], list2: Optional[ListNode]) -> Optional[ListNode]:
        l = list1
        r = list2
        final = ListNode()

        while l or r:
            if l.val < r.val:
                final = ListNode(l.val)
                next = l.next
                final.next = r if r.val < next.val else next
                l = final.next                

            else:
                final = ListNode(r.val)
                next = r.next
                final.next = l if l.val < next.val else next
                r = final.next 
        
```

problem in my part is i am creating node in each while loop
i should create once outside then reference it 