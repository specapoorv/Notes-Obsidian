### Container
is a datatype that provides storage for collection of unname objects (called elements)

like string datatype is actually a container 
container itself usually have a name 
we can do these stuff with it 
- Create a container (e.g. empty, with storage for some initial number of elements, from a list of values).
- Access to elements (e.g. get first element, get last element, get any element).
- Insert and remove elements.
- Get the number of elements in the container.

mostly container are homogenous, meaning elements aare of same dataype 
in cpp containers are implemented as class templates, so we can provide our own element data type

python supports heterogenous containers

## Array
an array is a container data type that stores a sequence of values **contiguously** (meaning each element is placed in an adjacent memory location, with no gaps)

there are three types 
- C - style arrays
- std::vector
- std::arrray

### Std::vector
``
```cpp
#include <vector>

int main()
{
	// Value initialization (uses default constructor)
	std::vector<int> empty{}; // vector containing 0 int elements

	return 0;
}
```

`std::vector<int>` declares a `std::vector` whose elements are of type `int`.
if we dont declare datatype compiler will deduce it on its own 

to access elements just use [] like empty['index']
(indexes are relative distances from 1st element)

`std::vector` has an explicit constructor (`explicit std::vector<T>(std::size_t)`) that takes a single `std::size_t` value defining the length of the `std::vector` to construct
```

std::vector<int> data( 10 ); // vector containing 10 int elements, value-initialized to 0
```

note that we used direct initialisation here 

if we use list initialisation 

```
std::vector<int> data{ 10 };
```

this will create a list 

```cpp
// Copy init
std::vector<int> v1 = 10;     // 10 not an initializer list, copy init won't match explicit constructor: compilation error

// Direct init
std::vector<int> v2(10);      // 10 not an initializer list, matches explicit single-argument constructor

// List init
std::vector<int> v3{ 10 };    // { 10 } interpreted as initializer list, matches list constructor

// Copy list init
std::vector<int> v4 = { 10 }; // { 10 } interpreted as initializer list, matches list constructor
std::vector<int> v5({ 10 });  // { 10 } interpreted as initializer list, matches list constructor

        // Default init
        std::vector<int> v6 {};       // {} is empty initializer list, matches default constructor
        std::vector<int> v7 = {};     // {} is empty initializer list, matches default constructor
```


#### A design choice that now gives problems
When you have an array:
- You need a number to say **how long it is**
- you need a number to say **which element you want**

Those two numbers should be the **same kind of number**, so every valid element can be accessed, and invalid ones are easy to detect.



