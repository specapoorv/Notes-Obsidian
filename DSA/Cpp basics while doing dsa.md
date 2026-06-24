```cpp
class Student {
private:
    int age;

public:
    void setAge(int a) {
        age = a;
    }

    int getAge() {
        return age;
    }
};

```
this is how you write about a class
in private goes all the data members (variables)
and in public goes all the functions 

private is only accessible inside class and cannot be accessed directly from outside

public can be accessed from outside

here i cant do this 
```cpp
Student s;
s.age = 18;

// i need to do this 

Student s;
s.setAge(18)

```

## from chatgpt crash course kinda
static array
int arr[5];

memory allocated on stack
size fixed at compile time and then you cannot resize, contiguous memory 

int* arr = new int[5];
memory allocated on heap
arr is a pointer (stored on stack), pointing to first element of heap memory 

but we must manually free memory:
delete[] arr;

this is dynamic because it can be decided at runtime

Dynamic arrays using `new`:
- Cannot resize
- You must manually manage memory
- Error-prone

```
#include <vector>
vector<int> v;
```

vector resizes automatically (internally uses heap memory and capacity doubling strategy?)

`v.push_back(10);`
adds element to array at the end, if size is smaller it allocates bigger memory

to slice an array 
```cpp
#include <iostream>
#include <vector>

int main() {
    std::vector<int> arr = {1,2,3,4,5,6,7,8};

    int start = 2;
    int end = 6;   // exclusive

    std::vector<int> slice(arr.begin() + start, arr.begin() + end);

    for (int x : slice)
        std::cout << x << " ";
}
```



cheatsheet
```cpp
v.push_back(x);   // add element
v.pop_back();     // remove last
v.size();         // number of elements
v.capacity();     // allocated space
v.empty();        // check if empty
v[i];             // access element
```

to sum an array
use `accumulate` 
```cpp
#include <numeric>

int total = std::accumulate(height.begin() + l + 1,
                            height.begin() + r,
                            0);
```
0 is the initial value of the sum


internally vector 
``` cpp
struct VectorInternal {
    int* data;       // pointer to heap memory
    size_t size;     // how many elements currently stored
    size_t capacity; // how much memory allocated
};
```

![[Pasted image 20260219223508.png]]
structs are just contiguous memory blocks

![[Pasted image 20260219223642.png]]
![[Pasted image 20260220191635.png]]

to go through a unordered_map you have to do this 
![[Pasted image 20260220203343.png]]

this is incorrect
![[Pasted image 20260220203403.png]]


## strings basics
```cpp
#include <string>
using namespace std;

string s = "hello";
// empty string
string s;
string s = "";

string s(5, 'a');   // "aaaaa"

// simple concatenation
string mainString;

for (string word : words) {
    mainString += word;
}

#include <sstream>

stringstream ss;

for (string word : words) {
    ss << word << " ";
}

string mainString = ss.str();

//to get lenthg we can do 
s.length()
s.size()

//accessing characters
s[0]
s.at[0] // throws error if index out of bounds

s += "abc";
s.append("abc");

s.insert(2, "XYZ");  

s.erase(2, 3);  
// erase 3 characters starting from index 2

string sub = s.substr(2, 4);  
// start at 2, length 4

int pos = s.find("abc");

if (pos != string::npos) {
    cout << "Found at " << pos;
}

s.replace(2, 3, "XYZ");

stoi(len) // to convert len to int
to_string(int) // to convert int to string

if (s1 == s2)
if (s1 < s2)   // lexicographical comparison

sort(words.begin(), words.end()); //lexicographically sorted

reverse(s.begin(), s.end());
count(s.begin(), s.end(), 'a');
transform(s.begin(), s.end(), s.begin(), ::toupper);


```

![[Pasted image 20260220223445.png]]


## 2d array
how do i do 2 for loop in cpp for a 2d list

![[Pasted image 20260221025639.png]]
![[Pasted image 20260221030944.png]]

## pair in cpp
```cpp
#include <iostream>
#include <utility>

int main() {
    std::pair<int, double> p;

    p.first = 10;
    p.second = 3.14;

    std::cout << p.first << " " << p.second;
}
```

it is basically 
struct {
    int first;
    int second;
};

get_lr is returning a pair of 2 values l r
auto [l, r] = get_lr(height, index);

you can also do 
pair<int, int> p;
p = {1, 1}

### heap / priority queue
```cpp
priority_queue<int> pq;

pq.push(10);      // insert
pq.push(5);
pq.push(20);

pq.top();         // returns largest element
pq.pop();         // removes largest element

pq.empty();       // true if empty
pq.size();        // number of elements


//min heap
priority_queue<int, vector<int>, greater<int>> pq;

//heap of pairs
priority_queue<pair<int,int>> pq;

sorts by first then second (if first equal)

pq.top().first;
pq.top().second;

vector<int> v = {1, 5, 3, 10};
priority_queue<int> pq(v.begin(), v.end());

//clearing a heap 
while (!pq.empty()) {
    pq.pop();
}


```

### Stack
```cpp
#include <iostream>
#include <stack>
using namespace std;

int main() {
    stack<int> s;

    s.push(10);
    s.push(20);
    s.push(30);

    cout << s.top() << endl; // 30

    s.pop();

    cout << s.top() << endl; // 20
}
```

|Operation|Code|Time|
|---|---|---|
|Push element|`s.push(x)`|O(1)|
|Remove top|`s.pop()`|O(1)|
|Access top|`s.top()`|O(1)|
|Check empty|`s.empty()`|O(1)|
|Size|`s.size()`|O(1)|

to iterate we have to do this
```cpp
while(!s.empty()){
    cout << s.top() << " ";
    s.pop();
}
```

```cpp
stack<int> s = {1};   // ❌ invalid

stack<int> s;  
s.push(1);

```

```cpp
class MinStack {
public:
    MinStack() {
        
    }
```
![[Pasted image 20260308005058.png]]
class = blueprint
object = actual instance
constructor = initialization when object created

![[Pasted image 20260308013735.png]]

![[Pasted image 20260308013821.png]]
 