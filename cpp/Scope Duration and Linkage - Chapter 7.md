we can use block statements (using { } ) to link a bunch of statement  like inside an if block etc
if we dont use block after if statement all statement wont run only the next statement executes if no block is used
```cpp
int main()
{
	std::cout << "Enter a positive number: ";
	int num{};
	std::cin >> num;


	if (num < 0)
	{ // block needed here so both statements execute if num is < 0
		std::cout << "Negative number entered.  Making positive.\n";
		num = -num;
	}

	std::cout << "You entered: " << num;

	return 0;
}
```




and we can nest blocks inside blocks not like functions
but 
```cpp
int main() // outer block
{
    int x { 5 }; // x enters scope and is created here

    { // nested block
        int y { 7 }; // y enters scope and is created here
    } // y goes out of scope and is destroyed here

    // y can not be used here because it is out of scope in this block

    return 0;
} // x goes out of scope and is destroyed here
```


coming back to namspaces
always define a namespace with first letter capital
and write like this
```cpp
// file name : foo.cpp
namespace Foo // define a namespace named Foo
{
    // This doSomething() belongs to namespace Foo
    int doSomething(int x, int y)
    {
        return x + y;
    }
}
```


to call a namespace we can use scope resolution operator (::) 
```cpp
int main()
{
    std::cout << Foo::doSomething(4, 3) << '\n'; // use the doSomething() that exists in namespace Foo
    return 0;
}
```

if we use (::) without prefix(here Foo) it will just look in global namespaces

so say we have define print() function inside namespace Foo and gloablly too

but we want to use global print() _inside Foo Namespace_  then use ::print() if we want to use Foo's print use simply print() without :: because we are calling it inside Foo namespace

to make *header files* also use namespace Foo { function name and types}

we can do nested namespaces and call like Foo::Goo::doSomething

*namespace aliases* we can do this
```cpp
int main()
{
    namespace Active = Foo::Goo; // active now refers to Foo::Goo

    std::cout << Active::add(1, 2) << '\n'; // This is really Foo::Goo::add()

    return 0;
} // The Active alias ends here
```




### Local and Global Variables
local variables have no linkage that is 
```cpp
int main()
{
    int x { 2 }; // local variable, no linkage

    {
        int x { 3 }; // this declaration of x refers to a different object than the previous x
    }

    return 0;
}
```

the way we declared this x variable twice we are doing something called 
**variable shadowing** that is the previous x was shadowed by the new initialisation
local variable can shadow a global variable too 
but we can use scope resolution operator to get global value

```cpp
#include <iostream>
int value { 5 }; // global variable

int main()
{
    int value { 7 }; // hides the global variable value
    ++value; // increments local value, not global value

    --(::value); // decrements global value, not local value (parenthesis added for readability)

    std::cout << "local variable value: " << value << '\n';
    std::cout << "global variable value: " << ::value << '\n';

    return 0;
} // local value is destroyed
```
(you can run this by going in reading mode and pressing run at the bottom right)

### Linkage
#### Internal Linkage
we know local variables have no linkage 
but global variables can be either internally linked or externally 
- internally linked means global variable only for that file
- externally means any other file compile with it can use that variable

by default global variables are *externally linked* but we can put `static` and make it internal variable
we use static here as well -> [click here](# Local Static Variables)  

```cpp
#include <iostream>

static int g_x{}; // non-constant globals have external linkage by default, but can be given internal linkage via the static keyword

const int g_y{ 1 }; // const globals have internal linkage by default
constexpr int g_z{ 2 }; // constexpr globals have internal linkage by default

int main()
{
    std::cout << g_x << ' ' << g_y << ' ' << g_z << '\n';
    return 0;
}
```

similar to variables, *functions behave the same* 

#### External Linkage
An identifier with **external linkage** can be seen and used both from the file in which it is defined, and from other code files (via a forward declaration)

we can also use extern like static to mark external but no need
but for const we must put extern

to actually use  a global variable in different file a forward declaration must be put via `extern` keyword
eg - 
`extern int g_x;` // forward declaration
`extern const int g_y;` // forward declaration

a [problem](#problem) (this is hyperlink)
if you do forward declaration of global functions etc 
and if you include it in 2 files and them compile them together it will give error saying more than 1 definitions given

### non-const global variables are evil
since global variables can be accessed anywhere they can also be changed anywhere now you wont be going through every file to check who changed it

thats why declare local variables as close to where they are used

### Inline functions and variables
we can create a new function to divert some small task into it that gives us many benefits like
- are easier to read and understand
- easier to update 

but  doing this there is a performance overhead 
```cpp
#include <iostream>

int min(int x, int y)
{
    return (x < y) ? x : y;
}

int main()
{
    std::cout << min(5, 6) << '\n';
    std::cout << min(3, 2) << '\n';
    return 0;
}
```
when it calls min, 
- CPU must store address of current instruction to return back after min() ends
- CPU must store values so they can be restored when returning
- Parameters x and y must be insantiated and then initialised

if function is large this overhead is negligible

fortunately for small functions we can use 
`inline expansion`
```cpp
#include <iostream>

int main()
{
    std::cout << ((5 < 6) ? 5 : 6) << '\n';
    std::cout << ((3 < 2) ? 3 : 2) << '\n';
    return 0;
}
```
it also allows the compiler to optimise more , since ((5 < 6) ? 5 : 6) is a constant expression it can further optimise it to simply (5)

historically we could have put `inline` keyword and the compiler would have done the above part if he wanted to

but now its used for a different problem
###### problem
In modern C++, the term `inline` has evolved to mean “multiple definitions are allowed”. Thus, an inline function is one that is allowed to be defined in multiple translation units (without violating the ODR).

so we can simply put `inline` keyword in front and compiler will de-duplicate them
but the *rule is multiple definitions are allowed as long as all are same*

but why not make all functions inline and define in header
because it will increase computation

#### Inline variables
works the same but available after c++ 17

before c++17 to use a global variable and to avoid the one definition rule simply header files with header guards were used and with namespaces 

but this means if 10 files have included that header file then it will be copied 10 times  because header guards just protect from re defining
and if we change any value in this then we need to re compile all 10 files to include header file = inefficient af
example :
```cpp
#include "constants.h"

namespace constants
{
    // We use extern to ensure these have external linkage
    extern constexpr double pi { 3.14159 };
    extern constexpr double avogadro { 6.0221413e23 };
    extern constexpr double myGravity { 9.2 }; // m/s^2 -- gravity is light on this planet
}
```

```cpp
#ifndef CONSTANTS_H
#define CONSTANTS_H

namespace constants
{
    // Since the actual variables are inside a namespace, the forward declarations need to be inside a namespace as well
    // We can't forward declare variables as constexpr, but we can forward declare them as (runtime) const
    extern const double pi;
    extern const double avogadro;
    extern const double myGravity;
}

#endif
```

so to avoid them
#### Global constants as inline variables
now we can include them in as many files and they will be instantiated once only
but still if we change values we need to recompile

```cpp
#ifndef CONSTANTS_H
#define CONSTANTS_H

// define your own namespace to hold constants
namespace constants
{
    inline constexpr double pi { 3.14159 }; // note: now inline constexpr
    inline constexpr double avogadro { 6.0221413e23 };
    inline constexpr double myGravity { 9.2 }; // m/s^2 -- gravity is light on this planet
    // ... other related constants
}
#endif
```

```cpp
#include "constants.h"

#include <iostream>

int main()
{
    std::cout << "Enter a radius: ";
    double radius{};
    std::cin >> radius;

    std::cout << "The circumference is: " << 2 * radius * constants::pi << '\n';

    return 0;
}
```

#### Local Static Variables
here we will tell in detail how static works inside a file, we already know putting static on a global variable means its internally linked now and not a global variable
but still *we need to be careful of the scopes* and lets see how it works for local variables

- key point : static means it changes its lifetime, now variable is destroyed when main.

```cpp
#include <iostream>

void incrementAndPrint()
{
    int value{ 1 }; // automatic duration by default
    ++value;
    std::cout << value << '\n';
} // value is destroyed here 

int main()
{
    incrementAndPrint();
    incrementAndPrint();
    incrementAndPrint();

    return 0;
}
```

(run this by going to read mode idk why its not printing 3 values)
anyways it will print all 2,2,2

putting  static int value { 1 }
we get 2, 3,, 4 because value is remembered
note even with static , it wont become global variable and so you cant access that outside that block

a very good use of this is for id generation
```cpp
int generateID()
{
    static int s_itemID{ 0 };
    return s_itemID++; // makes copy of s_itemID, increments the real s_itemID, then returns the value in the copy
}
```
you just call this function and then store it 


another use of static is for constant variables
when say we have an expensive object(that is creating/initialising that object is expensive) we dont want to initialize it again and again while calling function
but by putting static its now inititalised and wont be destroyed 

example we are taking value from a database but its constant so running again will just go through the database again and again 
so we can use static here

it will store that value in the static memory and not in the stack 

##### very good summary 
https://www.learncpp.com/cpp-tutorial/scope-duration-and-linkage-summary/
go through once 

### 'using' declarations and 'using' directives

*qualified name* when we defined a variable name using scope resolution operator or by member selection operator  ( #link add part where we discuss member selection here)

we can use unqualified name (without '::' ) by using declarations or directives 

##### directive
`using namespace std`
now we can do cout << "hello world!" << "\n";

but this poses a risk of unqualified access to all names of a namespace resulting into naming collision 
and if we do it for say 2 namespaces then they could include some same name variables which is problematic 

##### declaration
we can instead use like this
`using std::cout` 
and then do cout << "hello world!" << "\n";
but this wont work for say
cin >> x;

both follows normal block scoping rules 
hence *do not use using-statements in header files or global namespace or above any # include files*
because then some other file might accidently collide with it or some might call header above include and cpp goes sequentially so it wont be able to get the library

but can we use it inside a function inside header file, thats also no for the same reason dont include in header files at all

#doubts here 


### Unnamed and Inline Namespaces
- unnamed namespaced
	```cpp
#include <iostream>

namespace // unnamed namespace
{
    void doSomething() // can only be accessed in this file
    {
        std::cout << "v1\n";
    }
}

int main()
{
    doSomething(); // we can call doSomething() without a namespace prefix

    return 0;
}
```

you can see we just called it without namespace, so whats the use
now all indetifiers inside an unnamed namespace are treated as if they have internal linkage 

just how we did for functions
static then function
then all the content is internally linked only 

we can do for anything now using namespace

- inline namespaces
this is used when we have to version content
```cpp
#include <iostream>

inline namespace V1 // declare an inline namespace named V1
{
    void doSomething()
    {
        std::cout << "V1\n";
    }
}

namespace V2 // declare a normal namespace named V2
{
    void doSomething()
    {
        std::cout << "V2\n";
    }
}

int main()
{
    V1::doSomething(); // calls the V1 version of doSomething()
    V2::doSomething(); // calls the V2 version of doSomething()

    doSomething(); // calls the inline version of doSomething() (which is V1)

    return 0;
}
```

now if we want the default to be v2 just put inline infront of it instead
so we can push new version however we want giving us the control close to function instead of in big main() file



Write a function `int accumulate(int x)`. This function should return the sum of all of the values of `x` that have been passed to this function.


The following program should run and produce the output noted in comments:

```cpp
#include <iostream>

int main()
{
    std::cout << accumulate(4) << '\n'; // prints 4
    std::cout << accumulate(3) << '\n'; // prints 7
    std::cout << accumulate(2) << '\n'; // prints 9
    std::cout << accumulate(1) << '\n'; // prints 10

    return 0;
}
```

my solution : 
```cpp
int value{};

int accumulate(int x);
{
	value += x;
	std::cout << value;

}
```