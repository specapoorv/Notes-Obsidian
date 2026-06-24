| Operator                  | Symbol | Form   | Operation                       |
| ------------------------- | ------ | ------ | ------------------------------- |
| Addition assignment       | +=     | x += y | Add y to x                      |
| Subtraction assignment    | -=     | x -= y | Subtract y from x               |
| Multiplication assignment | *=     | x *= y | Multiply x by y                 |
| Division assignment       | /=     | x /= y | Divide x by y                   |
| Remainder assignment      | %=     | x %= y | Put the remainder of x / y in x |

|Operator|Symbol|Form|Operation|
|---|---|---|---|
|Prefix increment (pre-increment)|++|++x|Increment x, then return x|
|Prefix decrement (pre-decrement)|––|––x|Decrement x, then return x|
|Postfix increment (post-increment)|++|x++|Copy x, then increment x, then return the copy|
|Postfix decrement (post-decrement)|––|x––|Copy x, then decrement x, then return the copy|
Note that the postfix version takes a lot more steps, and thus may not be as performant as the prefix version.

now there are some **side effects** 
```cpp
int x { 5 };
    int value{ add(x, ++x) }; // undefined behavior: is this 5 + 6, or 6 + 6?
    // It depends on what order your compiler evaluates the function arguments in
```

this undefine behaviour is because of sequencing so
- avoid expressions where a variable is both modified and accessed without clear sequencing

|Operator|Symbol|Form|Operation|
|---|---|---|---|
|Comma|,|x, y|Evaluate x then y, returns value of y|

note that comma happens last even after assignment operator 
```cpp
z = (a, b); // evaluate (a, b) first to get result of b, then assign that value to variable z.
z = a, b; // evaluates as "(z = a), b", so z gets assigned the value of a, and b is evaluated and discarded.
```

- avoid comma operator except within for loops

|Operator|Symbol|Form|Meaning|
|---|---|---|---|
|Conditional|?:|c ? x : y|If conditional `c` is `true` then evaluate `x`, otherwise evaluate `y`|
so we can write 
```cpp
if (x > y)
	max = x;
else
	max = y;

// same thing we can write like this

max =( (x>y) ? x : y )
```

this is very useful 
say we want to initialise a variable but with conditions
then we cant write if else statement because anything inside those will destroyed once its done

```cpp
#include <iostream>

int main()
{
    constexpr bool inBigClassroom { false };

    if (inBigClassroom)
        constexpr int classSize { 30 };
    else
        constexpr int classSize { 20 };

    std::cout << "The class size is: " << classSize << '\n'; // Compile error: classSize not defined

    return 0;
}
```

this wont work but this will ->
```cpp
#include <iostream>

int main()
{
    constexpr bool inBigClassroom { false };
    constexpr int classSize { inBigClassroom ? 30 : 20 };
    std::cout << "The class size is: " << classSize << '\n';

    return 0;
}
```

we can use if else like this though ->
```cpp
#include <iostream>

int getClassSize(bool inBigClassroom)
{
    if (inBigClassroom)
        return 30;
    else
        return 20;
}

int main()
{
    const int classSize { getClassSize(false) };
    std::cout << "The class size is: " << classSize << '\n';

    return 0;
}
```


**note** : evaluation of most operators are prioritised above evaluation of conditional operator, so always **parenthise**
to avoid such errorrs
```cpp
#include <iostream>

int main()
{
    int x { 2 };
    int y { 1 };
    int z { 10 - x > y ? x : y };
    std::cout << z;

    return 0;
}
```
You might expect this to evaluate as `10 - (x > y ? x : y)` (which would evaluate to `8`) but it actually evaluates as `(10 - x) > y ? x : y` (which evaluates to `2`).
so write like this 
`int z {10 - (x > y ? x : y)}`

additional note :
- type of x and y should match (or be convertible through implicit conversion)

|Operator|Symbol|Form|Operation|
|---|---|---|---|
|Greater than|>|x > y|true if x is greater than y, false otherwise|
|Less than|<|x < y|true if x is less than y, false otherwise|
|Greater than or equals|>=|x >= y|true if x is greater than or equal to y, false otherwise|
|Less than or equals|<=|x <= y|true if x is less than or equal to y, false otherwise|
|Equality|==|x == y|true if x equals y, false otherwise|
|Inequality|!=|x != y|true if x does not equal y, false otherwise|
**note** always write like this for boolean
if (b1) instead of if (b1 == True)
and if (!b1) instead of if (b1 == False)

avoid using these operators on floating point values as they are not precise when very close
if its returning some float literal like 0.0 then fine


|perator|Symbol|Example Usage|Operation|
|---|---|---|---|
|Logical NOT|!|!x|true if x is false, or false if x is true|
|Logical AND|&&|x && y|true if x and y are both true, false otherwise|
|Logical OR|\||x \| y|true if either (or both) x or y are true, false otherwise|
**imp** these operators have very high precedance
```cpp
#include <iostream>

int main()
{
    int x{ 5 };
    int y{ 7 };

    if (!x > y)
        std::cout << x << " is not greater than " << y << '\n';
    else
        std::cout << x << " is greater than " << y << '\n';

    return 0;
}
```
this will print 5 is greater than 7 because
this is actually this operation :
if ((!x) > y)
since x = 5 then !x = 0 
putting operator on something with an int value is basically checking if the value is non zero or not, if non zero return True(1), and Not flips it to (0)

another example is 

```cpp
if (value == 0 || 1) // incorrect: if value is 0, or if 1
```
here it will check if 1 and not if value == 1 and if 1 means  if  True (1 implictely converted to bool True)

```cpp
if (value == 0 || value == 1) // correct: if value is 0, or if value is 1
```

`logical and` operator is good only 
except if it sees first statement is false then it wont see the next second or 3rd condition etc

so 
```cpp
if (x == 1 && ++y == 2)
    // do something
```

only when x == 1 y will be incremented here

>Short circuit evaluation may cause _Logical OR_ and _Logical AND_ to not evaluate the right operand. Avoid using expressions with side effects in conjunction with these operators.

- logical AND has higher precedenace than logical OR



##### quiz solution
```cpp
#include <iostream>
#include <string>

// Write the function getQuantityPhrase() here
std::string getQuantityPhrase(int qnt)
{
	std::string value {};
	if (qnt < 0)
		value = "negative";
	else if (qnt == 0)
		value = "no";
	else if (qnt == 1)
		value = "a single";
	else if (qnt == 2)
		value = "a couple of";
	else if (qnt == 3)
		value = "a few";
	else if (qnt > 3)
		value = "many";

	return value;
}

// Write the function getApplesPluralized() here

std::string getApplesPluralized(int qnt)
{
	std::string value {};
	if (qnt == 1)
		value = "apple";
	else 
		value = "apples";

	return value;
}

int main()
{
    constexpr int maryApples { 3 };
    std::cout << "Mary has " << getQuantityPhrase(maryApples) << ' ' << getApplesPluralized(maryApples) << ".\n";

    std::cout << "How many apples do you have? ";
    int numApples{};
    std::cin >> numApples;

    std::cout << "You have " << getQuantityPhrase(numApples) << ' ' << getApplesPluralized(numApples) << ".\n";

    return 0;
}
```


i wrote this it works but we can return inside if else itself 

**imp** we can use string_view instead we are already somewhere writing this string because our code has it so string view just refers to it istead of creating a new string through std::string

use string when you want to modify etc if we just want to refer it then string_view

