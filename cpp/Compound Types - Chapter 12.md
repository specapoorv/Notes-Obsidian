# Value Categories (l values and r values)

**expression** : a combination of literals, variables, operators and functions call that can be executed to produce a singular value
expressions can also evaluate to objects or functions

_type of expression_ : type of value/object/function 
_value category of expression_ : this indicates whether an expressions resolved to a value, an object of some kind or a function
so this is why x = 5; is valid but 5 = x; is not vlid 

now an **lvalue** = locator value is an expression that evaluates to _an indentifiable object or function_
```cpp
int main()
{
    int x { 5 };
    int y { x }; // x is an lvalue expression

    return 0;
}
```
In the above program, the expression `x` is an lvalue expression as it evaluates to variable `x` (which has an identifier).

lvalue has 2 types 
- modfiable : that is thath memory address can be modified
- non modifiable : remains constant
```cpp
int main()
{
    int x{};
    const double d{};

    int y { x }; // x is a modifiable lvalue expression
    const double e { d }; // d is a non-modifiable lvalue expression

    return 0;
}
```

**r-value** is an expression that evaluates to a _value_ 
**values that do not have a memory address you can assign to**.
```cpp
int return5()
{
    return 5;
}

int main()
{
    int x{ 5 }; // 5 is an rvalue expression
    const double d{ 1.2 }; // 1.2 is an rvalue expression

    int y { x }; // x is a modifiable lvalue expression
    const double e { d }; // d is a non-modifiable lvalue expression
    int z { return5() }; // return5() is an rvalue expression (since the result is returned by value)

    int w { x + 1 }; // x + 1 is an rvalue expression
    int q { static_cast<int>(d) }; // the result of static casting d to an int is an rvalue expression

    return 0;
```

return5() x+1 and static_cast all three produce temporary values that are not indentifiable objects

operators (like + - etc) expect operands to be r values

so why x = 5 is valid but 5 = x is not is because assignment operator expects the left operand to be a modifiable l value  expression and right operand to be a n r value 
and 5 = x, left operand is r value hence fails ]

then why 
int x{1};
int y{2};
x = y;
works ?

reason is y is l value but '=' wanted r value so it turn lvalue to rvalue
(note that int y{2}; here 2 is rvalue but y is modifiable lvalue)
_This means an lvalue can be used anywhere an rvalue is expected.  
An rvalue, on the other hand, will not implicitly convert to an lvalue._


++x is an lvalue
x++ is an rvalue

(go to 12.2 last part ++x one after you have studied function overload etc)

# Lvalue references
_reference_ is an alias of an existing object
any operation on reference is applied to the object being referenced 

like types of objects we have types of reference 
```cpp
// regular types
int        // a normal int type (not an reference)
int&       // an lvalue reference to an int object
double&    // an lvalue reference to a double object
const int& // an lvalue reference to a const int object
```

lvalue reference type is a variable that acts as a reference to an lvalue 
```cpp
#include <iostream>

int main()
{
    int x { 5 };    // x is a normal integer variable
    int& ref { x }; // ref is an lvalue reference variable that can now be used as an alias for variable x

    std::cout << x << '\n';  // print the value of x (5)
    std::cout << ref << '\n'; // print the value of x via ref (5)

    return 0;
}
```

we can do int &ref too it doesnt matter 
also a reference must be initialiased when it is declared 
obviosuly the object being referenced must be modfiable l value
because ref itself are non const lvalues

if theres a type mismatch, compiler will try to implicitely convert 
then there are more nuances in conversion like disallowing by list initialization and so on

references cant be changed to refer to another object
```cpp
#include <iostream>

int main()
{
    int x { 5 };
    int y { 6 };

    int& ref { x }; // ref is now an alias for x

    ref = y; // assigns 6 (the value of y) to x (the object being referenced by ref)
    // The above line does NOT change ref into a reference to variable y!

    std::cout << x << '\n'; // user is expecting this to print 5 but prints 6

    return 0;
}
```

so ref = y; just changed value of x 
ref scopes and durations are same as varibles
- A reference can be destroyed before the object it is referencing.
- The object being referenced can be destroyed before the reference. = *dangling reference*
this dangling leads to undefined behaviour 

**references are not objects** 
you can’t have a reference to a reference, since an lvalue reference must reference an identifiable object

```cpp
int main()
{
    const int x { 5 };    // x is a non-modifiable lvalue
    const int& ref { x }; // okay: ref is a an lvalue reference to a const value

    return 0;
}
```
but now we cant modify ref also 

```cpp
#include <iostream>

int main()
{
    int x { 5 };          // x is a modifiable lvalue
    const int& ref { x }; // okay: we can bind a const reference to a modifiable lvalue

    std::cout << ref << '\n'; // okay: we can access the object through our const reference
    ref = 7;                  // error: we can not modify an object through a const reference

    x = 6;                // okay: x is a modifiable lvalue, we can still modify it through the original identifier

    return 0;
}
```
now we can read both x and ref but modify only through x 

we can also reference to an rvalue surprisingly 
under the hood compiler creats a _temporary object_ that stores that rvalue and we refer to that 

If you try to bind a const lvalue reference to a value of a different type, the compiler will create a temporary object of the same type as the reference, initialize it using the value, and then bind the reference to the temporary.

so when theres type mismatch between reference and referant compiler creates a temp object matching reference type 
so now reference is referring to that converted temporary object and not the original object
*modifying a reference bound to a temporary does NOT affect the original object*

 When a constant lvalue reference is _directly_ bound to a temporary object, the lifetime of the temporary object is extended to match the lifetime of the reference.

what makes references useful?
```cpp
#include <iostream>

void printValue(int y)
{
    std::cout << y << '\n';
} // y is destroyed here

int main()
{
    int x { 2 };

    printValue(x); // x is passed by value (copied) into parameter y (inexpensive)

    return 0;
}
```
here we value of x is copied into parameter y which then prints it 
because of int it wasnt that expensive but if it wasstring type it is pretty expensive to copy

instead of doing _pass by value_ we can do _pass by reference_ 
```cpp
#include <iostream>
#include <string>

void printValue(std::string& y) // type changed to std::string&
{
    std::cout << y << '\n';
} // y is destroyed here

int main()
{
    std::string x { "Hello, world!" };

    printValue(x); // x is now passed by reference into reference parameter y (inexpensive)

    return 0;
}
```
now when we call printvalue(x) lvalue reference y is bound to x 

```cpp
#include <iostream>

void addOne(int y) // y is a copy of x
{
    ++y; // this modifies the copy of x, not the actual object x
}

int main()
{
    int x { 5 };

    std::cout << "value = " << x << '\n';

    addOne(x);

    std::cout << "value = " << x << '\n'; // x has not been modified
    // this also prints 5

    return 0;
}
```

```cpp
#include <iostream>

void addOne(int& y) // y is bound to the actual object x
{
    ++y; // this modifies the actual object x
}

int main()
{
    int x { 5 };

    std::cout << "value = " << x << '\n';

    addOne(x);

    std::cout << "value = " << x << '\n'; // x has been modified
    // this prints 6 now 

    return 0;
}
```

but now reference problems comes
go back to definition of reference 
reference can only bind to a modifiable lvalue
so we cant bind it to non modifiable l value and it will also throw an error when we bind it to r value (although we can but here it will give error)

```cpp
#include <iostream>

void printRef(const int& y) // y is a const reference
{
    std::cout << y << '\n';
}

int main()
{
    int x { 5 };
    printRef(x);   // ok: x is a modifiable lvalue, y binds to x

    const int z { 5 };
    printRef(z);   // ok: z is a non-modifiable lvalue, y binds to z

    printRef(5);   // ok: 5 is rvalue literal, y binds to temporary int object

    return 0;
}
```

now this fixes everything
this called passing by const reference

but now we cant change the value too
```cpp
void addOne(const int& ref)
{
    ++ref; // not allowed: ref is const
}
```

As a rule of thumb, pass fundamental types by value and class types by const reference.

If you aren’t sure what to do, pass by const reference, as you’re less likely to encounter unexpected behavior.

![[Pasted image 20250914181428.png]]

# Pointers
_address-of operator(&)_ returns the memory address of its operand
usaged : &x
- When following a type name, & denotes an lvalue reference: `int& ref`.
- When used in a unary context in an expression, & is the address-of operator: `std::cout << &x`.
- When used in a binary context in an expression, & is the Bitwise AND operator: `std::cout << x & y`.

_dereference operator(*)_ returns the value at a given memory address as an lvalue 

now a pointer is an _object_ that stores the _memory address_ as its value (smart pointers are little different)
and so pointer also has types (int*)
_type of pointer_ tells what kind of object pointer is pointing at so compiler can interpret accordingly
```cpp
int main()
{
    int x { 5 };    // normal variable
    int& ref { x }; // a reference to an integer (bound to x)

    int* ptr;       // a pointer to an integer

    return 0;
}
```
note that in declaring a pointer we need not initialize it these are called wild pointers and put dereference operator near its type

```cpp
int* ptr1, ptr2;   // incorrect: ptr1 is a pointer to an int, but ptr2 is just a plain int!
int* ptr3, * ptr4; // correct: ptr3 and ptr4 are both pointers to an int
```
wild pointers contain garbage address and dereferencing it will give undefined behaviour

(pointer nomenclature : xpointer = pointer to x, integer pointer = pointer to an integer)

```cpp
int main()
{
    int i{ 5 };
    double d{ 7.0 };

    int* iPtr{ &i };     // ok: a pointer to an int can point to an int object
    int* iPtr2 { &d };   // not okay: a pointer to an int can't point to a double object
    double* dPtr{ &d };  // ok: a pointer to a double can point to a double object
    double* dPtr2{ &i }; // not okay: a pointer to a double can't point to an int object

    return 0;
}
```

```cpp
int* ptr{ 5 }; // not okay
int* ptr{ 0x0012FF7C }; // not okay, 0x0012FF7C is treated as an integer literal
```

we can use assignment with pointers to chage whats its pointing at and we can also change the value its pointing at 

```cpp
    ptr = &y; // // change ptr to point at y
```
```cpp
    *ptr = 6; // The object at the address held by ptr (x) assigned value 6 (note that ptr is dereferenced here)
```

**pointers and lvalue references behave similarly**
```cpp
#include <iostream>

int main()
{
    int x{ 5 };
    int& ref { x };  // get a reference to x
    int* ptr { &x }; // get a pointer to x

    std::cout << x;
    std::cout << ref;  // use the reference to print x's value (5)
    std::cout << *ptr << '\n'; // use the pointer to print x's value (5)

    ref = 6; // use the reference to change the value of x
    std::cout << x;
    std::cout << ref;  // use the reference to print x's value (6)
    std::cout << *ptr << '\n'; // use the pointer to print x's value (6)

    *ptr = 7; // use the pointer to change the value of x
    std::cout << x;
    std::cout << ref;  // use the reference to print x's value (7)
    std::cout << *ptr << '\n'; // use the pointer to print x's value (7)

    return 0;
```
The primary difference is that with pointers, we need to explicitly get the address to point at, and we have to explicitly dereference the pointer to get the value. With references, the address-of and dereference happens implicitly.

there are other differences also 
ref cant be changed, pointers can
ref arent object pointers are
ref must bound to an object, pointer can point to nothing

_It’s worth noting that the address-of operator (&) doesn’t return the address of its operand as a literal (as C++ doesn’t support address literals). Instead, it returns a pointer to the operand (whose value is the address of the operand). In other words, **given variable `int x`, `&x` returns an `int*` holding the address of `x`.**_

32 bit computers uses 32 bits memory address so pointers in that occupies 32 bits = 4 bytes
in 64 bits they will occupy 8 bytes

##### dangling pointer
just like dangling reference
dereferencing this = undefined behaviour 
##### Null pointers
```cpp
int main()
{
    int* ptr {}; // ptr is now a null pointer, and is not holding an address

    return 0;
}
```
we can then assign it to some address using = 
```cpp
int main()
{
    int* ptr { nullptr }; // can use nullptr to initialize a pointer to be a null pointer

    int value { 5 };
    int* ptr2 { &value }; // ptr2 is a valid pointer
    ptr2 = nullptr; // Can assign nullptr to make the pointer a null pointer

    someFunction(nullptr); // we can also pass nullptr to a function that has a pointer parameter

    return 0;
}
```

we can also assign an exisitng pointer to be null pointer by passing _nullptr_ keyword like true and false
an integral value of `0` converts to Boolean value `false`, and any other integral value converts to Boolean value `true`.
similarly - 
 pointers will also implicitly convert to Boolean values: a null pointer converts to Boolean value `false`, and a non-null pointer converts to Boolean value `true`

use nullptrs to avoid dangling pointers 
```cpp
// Assume ptr is some pointer that may or may not be a null pointer
if (ptr) // if ptr is not a null pointer
    std::cout << *ptr << '\n'; // okay to dereference
else
    // do something else that doesn't involve dereferencing ptr (print an error message, do nothing at all, etc...)
```


a pointer should be a valid pointer or be a null ptr
and favor references over pointers wherever possible 

lets talk about const pointers now 
```cpp
int main()
{
    const int x { 5 }; // x is now const
    int* ptr { &x };   // compile error: cannot convert from const int* to int*
    
    const int* ptr { &x }; // okay: ptr is pointing to a "const int"

    return 0;
}
```

but note that pointer to const is not constant itself we can change it to some different const int y variable too 

and we can use it like this too if we dont want to change through pointers like references
```cpp
int main()
{
    int x{ 5 }; // non-const
    const int* ptr { &x }; // ptr points to a "const int"

    *ptr = 6;  // not allowed: ptr points to a "const int" so we can't change the value through ptr
    x = 6; // allowed: the value is still non-const when accessed through non-const identifier x

    return 0;
}
```

#### Const Pointer
its a pointer whose address cant be changed
```cpp
int main()
{
    int x{ 5 };
    int* const ptr { &x }; // const after the asterisk means this is a const pointer

    return 0;
}
```

and obviously it must be initialised while declaring
here we can do * ptr = 6; to change value of x

we can do _const pointer_ to _const value_ we can only dereference here

### Pass by address
we saw pass by value and pass by reference 

```cpp
#include <iostream>
#include <string>

void printByValue(std::string val) // The function parameter is a copy of str
{
    std::cout << val << '\n'; // print the value via the copy
}

void printByReference(const std::string& ref) // The function parameter is a reference that binds to str
{
    std::cout << ref << '\n'; // print the value via the reference
}

void printByAddress(const std::string* ptr) // The function parameter is a pointer that holds the address of str
{
    std::cout << *ptr << '\n'; // print the value via the dereferenced pointer
}

int main()
{
    std::string str{ "Hello, world!" };

    printByValue(str); // pass str by value, makes a copy of str
    printByReference(str); // pass str by reference, does not make a copy of str
    printByAddress(&str); // pass str by address, does not make a copy of str

    return 0;
}
```
pass by reference and pass by address are highly similar 
in pass by address, address is copied to the pointer parameter

obv here we could have passed an already exisitng pointer of str if we had one instead of giving address
here printByAddress(ptr1); value of already exisitng pointer, ptr1 is copied into the parameter pointer ptr

and obv this modifies the arguements value 
if we dont want modification

function parameter should be a _pointer-to-const_ that is 
const int* ptr
```cpp
void changeValue(const int* ptr) // note: ptr is now a pointer to a const
{
    *ptr = 6; // error: can not change const value
}
```

obviously in a function making a pointer constant that is its address wont change has no value so adding it is bad practice!

```cpp
include <iostream>

void print(int* ptr)
{
    if (!ptr) // if ptr is a null pointer, early return back to the caller
        return;

    // if we reached this point, we can assume ptr is valid
    // so no more testing or nesting required

    std::cout << *ptr << '\n';
}

int main()
{
	int x{ 5 };

	print(&x);
	print(nullptr);

	return 0;
}
```

a good code  example above

(read assert bullshit)
```cpp
#include <iostream>
#include <cassert>

void print(const int* ptr) // now a pointer to a const int
{
	assert(ptr); // fail the program in debug mode if a null pointer is passed (since this should never happen)

	// (optionally) handle this as an error case in production mode so we don't crash if it does happen
	if (!ptr)
		return;

	std::cout << *ptr << '\n';
}

int main()
{
	int x{ 5 };

	print(&x);
	print(nullptr);

	return 0;
}
```


but the above code had problems it it passes null values it just aborts 
pass by reference hence is better because it can also print rvalues
```cpp
#include <iostream>

void printByValue(int val) // The function parameter is a copy of the argument
{
    std::cout << val << '\n'; // print the value via the copy
}

void printByReference(const int& ref) // The function parameter is a reference that binds to the argument
{
    std::cout << ref << '\n'; // print the value via the reference
}

void printByAddress(const int* ptr) // The function parameter is a pointer that holds the address of the argument
{
    std::cout << *ptr << '\n'; // print the value via the dereferenced pointer
}

int main()
{
    printByValue(5);     // valid (but makes a copy)
    printByReference(5); // valid (because the parameter is a const reference)
    printByAddress(&5);  // error: can't take address of r-value

    return 0;
```


#### Optional argument
```cpp
#include <iostream>

void printIDNumber(const int *id=nullptr)
{
    if (id)
        std::cout << "Your ID number is " << *id << ".\n";
    else
        std::cout << "Your ID number is not known.\n";
}

int main()
{
    printIDNumber(); // we don't know the user's ID yet

    int userid { 34 };
    printIDNumber(&userid); // we know the user's ID now

    return 0;
}
```

this is like doing =None in python
but function overloading is better alternative to acheive same result  ->
```cpp
#include <iostream>

void printIDNumber()
{
    std::cout << "Your ID is not known\n";
}

void printIDNumber(int id)
{
    std::cout << "Your ID is " << id << "\n";
}

int main()
{
    printIDNumber(); // we don't know the user's ID yet

    int userid { 34 };
    printIDNumber(userid); // we know the user is 34

    printIDNumber(62); // now also works with rvalue arguments

    return 0;
}
```

inside function we cant change the pointer itself see this
```cpp
#include <iostream>

// [[maybe_unused]] gets rid of compiler warnings about ptr2 being set but not used
void nullify([[maybe_unused]] int* ptr2)
{
    ptr2 = nullptr; // Make the function parameter a null pointer
}

int main()
{
    int x{ 5 };
    int* ptr{ &x }; // ptr points to x

    std::cout << "ptr is " << (ptr ? "non-null\n" : "null\n");

    nullify(ptr);

    std::cout << "ptr is " << (ptr ? "non-null\n" : "null\n");
    return 0;
}
```
here both prints are ptr is non null
because nullify couldnt change the ptr why?
![[Pasted image 20250914200621.png]]
 to actually nullify it we need to _pass the pointer by reference_ that is we are doing _pass the address by reference_
```cpp
#include <iostream>

void nullify(int*& refptr) // refptr is now a reference to a pointer
{
    refptr = nullptr; // Make the function parameter a null pointer
}

int main()
{
    int x{ 5 };
    int* ptr{ &x }; // ptr points to x

    std::cout << "ptr is " << (ptr ? "non-null\n" : "null\n");

    nullify(ptr);

    std::cout << "ptr is " << (ptr ? "non-null\n" : "null\n");
    return 0;
}
```



references are normally implemented by the compiler using pointers. This means that behind the scenes, pass by reference is essentially just a pass by address.
