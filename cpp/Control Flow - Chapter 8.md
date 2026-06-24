
| Category               | Meaning                                                                                   | Implemented in C++ by            |
| ---------------------- | ----------------------------------------------------------------------------------------- | -------------------------------- |
| Conditional statements | Causes a sequence of code to execute only if some condition is met.                       | if, else, switch                 |
| Jumps                  | Tells the CPU to start executing the statements at some other location.                   | goto, break, continue            |
| Function calls         | Jump to some other location and back.                                                     | function calls, return           |
| Loops                  | Repeatedly execute some sequence of code zero or more times, until some condition is met. | while, do-while, for, ranged-for |
| Halts                  | Terminate the program.                                                                    | std::exit(), std::abort()        |
| Exceptions             | A special kind of flow control structure designed for error handling.                     | try, throw, catch                |

#### some basic recap
```cpp
#include <iostream>

int main()
{
    if (true)
        int x{ 5 };
    else
        int x{ 6 };

    std::cout << x << '\n';

    return 0;
}
```

this wont compile because if no blocks compiler puts a block for the first statement only, if there are other statements after say int x {5} then it wont be in if 
also this wont work because  x gets destroyed 

so best practice :
if there are multiple statements put block
if there is single statement do in one line like this 
`if (age >= minDrinkingAge) purchaseBeer();`

 also 
 imp note 
 ```cpp
if (nuclearCodesActivated()); // note the semicolon at the end of this line
    blowUpTheWorld();
```

because of the semicolon it behaves like this 
```cpp
if (nuclearCodesActivated())
    ; // the semicolon acts as a null statement
blowUpTheWorld(); // and this line always gets executed!
```

in python:
pass keyword acts as null statement 

#### Constexpr if statements
normally we eavlue if condiiotns at runtime but if condition is constexpr then no need
example:
```cpp
#include <iostream>

int main()
{
	constexpr double gravity{ 9.8 };

	// reminder: low-precision floating point literals of the same type can be tested for equality
	if (gravity == 9.8) // constant expression, always true
		std::cout << "Gravity is normal.\n";   // will always be executed
	else
		std::cout << "We are not on Earth.\n"; // will never be executed

	return 0;
}
```


if we put `if constexpr` then it will check the code at compile time itself and compile like this 
```cpp
int main()
{
	constexpr double gravity{ 9.8 };

	std::cout << "Gravity is normal.\n";

	return 0;
}
```
### Switch Statement
now we can chain multiple if else statements but its inefficient because for each if it evaluates 

condition in switch must evaluate to integral types only (or enumerate types also)
reason is because switch uses jump tables which only accepts integers
	think of jump tables like an array with its index is the evaluating value and the value at that index is the result
	so when evaluating it just goes on that array and gets that result

##### Case Labels
we can put case and then the value we want to evaluate our constant with and its statement after it 

now
```cpp
#include <iostream>

void printDigitName(int x)
{
    switch (x) // x is evaluated to produce value 2
    {
    case 1:
        std::cout << "One";
        return;
    case 2: // which matches the case statement here
        std::cout << "Two"; // so execution starts here
        return; // and then we return to the caller
    case 3:
        std::cout << "Three";
        return;
    default:
        std::cout << "Unknown";
        return;
    }
}

int main()
{
    printDigitName(2);
    std::cout << '\n';

    return 0;
}
```

now here since x = 2 it directly jumps to the case 2 part without evaluating all the other case labels

each case label must be different 
```cpp
switch (x)
{
case 54:
case 54:  // error: already used value 54!
case '6': // error: '6' converts to integer value 54, which is already used
}
```

##### Default label 
if theres no case label then it falls to default label 
we can write simply like this 
```cpp
void ...{
	case ...

	default:
		std...
		return;
}
```
#### Break Statement
we can use break instead of return to get out of that block not the whole function
return = stops the execution of that function
break = stops the execution of that block (switch/if/else etc)

##### Fallthrough
We need to add a return or break statement in switch always
otherwise this will happen
```cpp
#include <iostream>

int main()
{
    switch (2)
    {
    case 1: // Does not match
        std::cout << 1 << '\n'; // Skipped
    case 2: // Match!
        std::cout << 2 << '\n'; // Execution begins here
    case 3:
        std::cout << 3 << '\n'; // This is also executed
    case 4:
        std::cout << 4 << '\n'; // This is also executed
    default:
        std::cout << 5 << '\n'; // This is also executed
    }

    return 0;
}
```

##### replacing multiple or in an 'if' statement
```cpp
bool isVowel(char c)
{
    switch (c)
    {
    case 'a': // if c is 'a'
    case 'e': // or if c is 'e'
    case 'i': // or if c is 'i'
    case 'o': // or if c is 'o'
    case 'u': // or if c is 'u'
    case 'A': // or if c is 'A'
    case 'E': // or if c is 'E'
    case 'I': // or if c is 'I'
    case 'O': // or if c is 'O'
    case 'U': // or if c is 'U'
        return true;
    default:
        return false;
    }
}
```
but this is not fallthrough because theres 1 return statement and after that it doesnt go into any executing statements

#### Scope of Switch
we dont need to define blocks after each case label to define the scope
that is the problem in if that is only after if 1 statement is considered in scope if no braces doesnt exist here

```cpp
switch (1)
{
    int a; // okay: definition is allowed before the case labels
    int b{ 5 }; // illegal: initialization is not allowed before the case labels

case 1:
    int y; // okay but bad practice: definition is allowed within a case
    y = 4; // okay: assignment is allowed
    break;

case 2:
    int z{ 4 }; // illegal: initialization is not allowed if subsequent cases exist
    y = 5; // okay: y was declared above, so we can use it here too
    break;

case 3:
    break;
}
```
### Goto Statements
```cpp
#include <iostream>
#include <cmath> // for sqrt() function

int main()
{
    double x{};
tryAgain: // this is a statement label
    std::cout << "Enter a non-negative number: ";
    std::cin >> x;

    if (x < 0.0)
        goto tryAgain; // this is the goto statement

    std::cout << "The square root of " << x << " is " << std::sqrt(x) << '\n';
    return 0;
}
```

**statement labels** scope is limited to a function
goto statement can also jump forward

note  that statement label behaves like an if else 
you have to put ':' and some null statement too = ;
example
end: // a statement label
	;


#### While statements 
same as python

but what if we want do something like this
```cpp
#include <iostream>

int main()
{
    int selection {};
    bool invalid { true }; // new variable just to gate the loop

    while (invalid)
    {
        std::cout << "Please make a selection: \n";
        std::cout << "1) Addition\n";
        std::cout << "2) Subtraction\n";
        std::cout << "3) Multiplication\n";
        std::cout << "4) Division\n";

        std::cin >> selection;
        invalid = (selection < 1 || selection > 4);
    }

    // do something with selection here
    // such as a switch statement

    std::cout << "You selected option #" << selection << '\n';

    return 0;
}
```

we just want the loop to run if the selection was invalid
it works but adds a variable and complexity

also we cant do something like this 
```cpp
#include <iostream>

int main()
{
    // selection must be declared outside while-loop, so we can use it later
    int selection {}; // value initialized to 0

    while (selection < 1 || selection > 4)
    {
        std::cout << "Please make a selection: \n";
        std::cout << "1) Addition\n";
        std::cout << "2) Subtraction\n";
        std::cout << "3) Multiplication\n";
        std::cout << "4) Division\n";
        std::cin >> selection;
    }

    // do something with selection here
    // such as a switch statement

    std::cout << "You selected option #" << selection << '\n';

    return 0;
}
```
here we have initiliased selection as 0 but what happens when 0 was a valid choice so again very problematic

#### Do while statements
```cpp
#include <iostream>

int main()
{
    // selection must be declared outside of the do-while-loop, so we can use it later
    int selection {};

    do
    {
        std::cout << "Please make a selection: \n";
        std::cout << "1) Addition\n";
        std::cout << "2) Subtraction\n";
        std::cout << "3) Multiplication\n";
        std::cout << "4) Division\n";
        std::cin >> selection;
    }
    while (selection < 1 || selection > 4);

    // do something with selection here
    // such as a switch statement

    std::cout << "You selected option #" << selection << '\n';

    return 0;
}
```

so it works like while only but first it goes into do always and then inside the while condition loop 


but do while loop is uncommon to use 

### For Loop 

for (init-statement; condition; end-expression)
   statement;

```cpp
#include <iostream>

int main()
{
    for (int i{ 1 }; i <= 10; ++i)
        std::cout << i << ' ';

    std::cout << '\n';

    return 0;
}
```


we can do like this also
```cpp
#include <iostream>

int main()
{
    int i{ 0 };
    for ( ; i < 10; ) // no init-statement or end-expression
    {
        std::cout << i << ' ';
        ++i;
    }

    std::cout << '\n';

    return 0;
}
```

note that if we used 
for (;;)
	statement;

is exactly similar to 
while (true)
	statement;


### Break vs Return
 A `break` statement terminates the switch or loop, and execution continues at the first statement beyond the switch or loop. A `return` statement terminates the entire function that the loop is within, and execution continues at point where the function was called
 