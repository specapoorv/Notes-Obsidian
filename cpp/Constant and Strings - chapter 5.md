a constant variable is variable whoe after initialisation can not be changed
just add const first
const int x { 5 };
and you must initialise them or else it wont work
we can also initialise them with other variables
const int x { y };

its a very good method now compiler can optimise etc

https://www.learncpp.com/cpp-tutorial/the-as-if-rule-and-compile-time-optimization/

this is how compiler automatically optimises the code 

- constant expression is a value that can be evaluated at compile time not just runtime
so for eg
constexpr int x = 5 + 3;
here compiler doesnt calculate during program executing it already knows its 8

one way to create a variable that can be used in constant - expression is by putting const 
but it doesnt work always 

it depends on how the variable is define too
instead of `const` in a variable’s declaration. A **constexpr** variable is always a compile-time constant. As a result, a constexpr variable must be initialized with a constant expression, otherwise a compilation error will result.


```cpp

// The return value of a non-constexpr function is not constexpr
int five()
{
    return 5;
}

int main()
{
    constexpr double gravity { 9.8 }; // ok: 9.8 is a constant expression
    constexpr int sum { 4 + 5 };      // ok: 4 + 5 is a constant expression
    constexpr int something { sum };  // ok: sum is a constant expression
    
    std::cout << "Enter your age: ";
    int age{};
    std::cin >> age;

    constexpr int myAge { age };      // compile error: age is not a constant expression
    constexpr int f { five() };       // compile error: return value of five() is not constexpr

    return 0;
}
```

because functions execute at runtime, return value of a function is not constexpr
also c

in conclusion *constexpr is const without compiler fixing issues and it will give us errors* 
- `const` means that the value of an object cannot be changed after initialization. The value of the initializer may be known at compile-time or runtime. The const object can be evaluated at runtime.
- `constexpr` means that the object can be used in a constant expression. The value of the initializer must be known at compile-time. The constexpr object can be evaluated at runtime or compile-time.

#### std::string
we dont have a datatype for string so we have std library for it

it allocates and stores the character usually on a heap 
and this std::string is a container that also *owns* the data which means its respsonsible for managing it etc

#### std::string_view 
its a now owning, read only view of a string
basically it simply points to existing character data (no copying)

