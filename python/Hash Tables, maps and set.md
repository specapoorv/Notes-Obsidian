Hashing involves the process of mapping inputs, known as keys, to outputs, also known as values, through the use of a hash function, which is based on a mathematical algorithm

so hashing is:
transforming keys into hash values with hash function

this allows us to allocate different indexes of array as storage to different hash function output 

example
we want to store countries name in an array
we pass each country name (keys) into hash function
lets say hash function gives us number of letters of each country and stores in the respective index
![[Pasted image 20260216173643.png]]

now we know the index of each element in our array

so hash table = organised array

we need to find a hash function that minimises collisions(when 2 keys have same output) and minimises memory usage

### Division method
the index is defined as the remainder of the division between the key and a chosen number, often prime

![[Pasted image 20260216174026.png]]

![[Pasted image 20260216174013.png]]

### Multiplication method
key is multiplied by a constant and then floored
better because when the size of the hash table is not prime, uniformly distributing the hash values across the hash table is easier done by simply adjusting the constant **_A_**.

A is preffered to be irrational like golden ratio or its reciprocal because they introduce more randomness and variability 

### Dealing with collisions

#### Open addressing 
**Linear probing** that is
![[Pasted image 20260216174726.png]]
that is fine until free

then we have **quadratic probing** search in i^2 instead of i 
![[Pasted image 20260216174806.png]]

**Double hashing**
here we have 2 hash function 
![[Pasted image 20260216174923.png]]

**seperate chaining** 
you just put a linked list 
![[Pasted image 20260216175045.png]]


### Load factor
The load factor of a hash table is the **ratio** between the number of elements in the hash table and the size of the hash table. It essentially signifies **how full a hash table is**. The higher the load factor, the higher the collisions
By establishing a load factor threshold, typically **0.75**, we can ensure that if the ratio of stored elements to the size of the hash table surpasses this pre-set limit, a larger hash table is created.

### Implementation
in Python, **all dictionaries (`dict`) are implemented as hash maps internally**.

``` python
Example:  
  
# Creating a hash table to store fruits based on their first letter  
hash_table = {}  
hash_table['A'] = 'Apple'  
hash_table['B'] = 'Banana'  
hash_table['O'] = 'Orange'  
  
# Accessing a fruit based on its first letter  
print(hash_table['A']) # Output: 'Apple'  
print(hash_table['B']) # Output: 'Banana'  
print(hash_table['O']) # Output: 'Orange'
```

```cpp
#include <unordered_map>
using namespace std;

unordered_map<string, int> fruitCount;
fruitCount["apple"] = 5;   // key = apple, value = 5
```

## Hash set
in hash table we stored in key, value pairs whereas in hash sets data is stored as objects

Hash Map:   {apple: 5, banana: 3}   → key: fruit, value: quantity
Hash Set:   {apple, banana}         → only keys, no values


![[Pasted image 20260216180503.png]]
![[Pasted image 20260216180515.png]]


### Implementation
```python
# Create an empty hash set
my_set = set()

# Insert elements
my_set.add("apple")
my_set.add("banana")
my_set.add("orange")

# Check if an element exists
if "apple" in my_set:
    print("Apple is present")

# Remove an element
my_set.remove("banana")  # raises KeyError if not present
my_set.discard("banana") # safe, doesn't raise error if absent

# Iterate over set
for fruit in my_set:
    print(fruit)

```

```cpp
#include <iostream>
#include <unordered_set>
using namespace std;

int main() {
    // Create a hash set
    unordered_set<string> fruits;

    // Insert elements
    fruits.insert("apple");
    fruits.insert("banana");
    fruits.insert("orange");

    // Check if an element exists
    if (fruits.find("apple") != fruits.end()) {
        cout << "Apple is present" << endl;
    }

    // Remove an element
    fruits.erase("banana");

    // Iterate over elements
    for (const string &fruit : fruits) {
        cout << fruit << endl;
    }

    return 0;
}

```
