 in cpp we define function like this 
 
```
returnType functionName() // This is the function header (tells the compiler about the existence of the function)
{
    // This is the function body (tells the compiler what the function does)
}
```


returnType is the data type of returned value after running function
if we dont want the function to return anything use
`returnType = void`

```
#include <iostream>

// int is the return type
// A return type of int means the function will return some integer value to the caller (the specific value is not specified here)
int returnFive()
{
    // the return statement provides the value that will be returned
    return 5; // return the value 5 back to the caller
}

int main()
{
    std::cout << returnFive() << '\n'; // prints 5
    std::cout << returnFive() + 2 << '\n'; // prints 7

    returnFive(); // okay: the value 5 is returned, but is ignored since main() doesn't do anything with it

    return 0;
}
```

this return 0; just tells the os that program ran successfully 

adding parameters is simple
just do this 
void function(int value)
{
	your code here
}

and we can call it simply 
int num;
function(num);


see this cool example :

int getValueFromUser()
{
 	std::cout << "Enter an integer: ";
	int input{};
	std::cin >> input;

	return input;
}

void printDouble(int value) // This function now has an integer parameter
{
	std::cout << value << " doubled is: " << value * 2 << '\n';
}

int main()
{
	int num { getValueFromUser() };

	printDouble(num);

	return 0;
}

we can do even better!

int getValueFromUser()
{
 	std::cout << "Enter an integer: ";
	int input{};
	std::cin >> input;

	return input;
}

void printDouble(int value)
{
	std::cout << value << " doubled is: " << value * 2 << '\n';
}

int main()
{
	printDouble(getValueFromUser());

	return 0;
}


_we are using the return value of function getvaluefromuser()_ directly as an argument to function printdouble()

- note : 
	int function(int value) 
	{
		return something;
	}

	int num{function()};  this is valid


and as usual variable defined inside functions are called *local variables* and when that function ends that local variable is deallocated 

note that the parameters are also local variables, 
local variables are defined inside the function
parameters are also created when the function is called and are destroyed afetrwards



##### Forward declarattions
in cpp if we define a function below main it wont run because it has never seen that function 
so
we can add a forward declaration  
which is just like insantiating to tell that a function exists

int add(int x, int y); // forward declaration of add() (using a function declaration)

int main()
{
    std::cout << "The sum of 3 and 4 is: " << add(3, 4) << '\n'; // this works because we forward declared add() above
    return 0;
}

int add(int x, int y) // even though the body of add() isn't defined until here
{
    return x + y;
}


> declaration : basically telling it exists like a variable or function
> definition : whole method that declares and uses it etc 

#### Namespaces
there can be naming collisions due to multiple files having variables with same name etc
solutions is to use namespace 
its a container that lets us group code and prevent conflict by giving a context 
analogy :
>Let’s say you are driving to a friend’s house for the first time, and the address given to you is 245 Front Street in Mill City. Upon reaching Mill City, you take out your map, only to discover that Mill City actually has two different Front Streets across town from each other! Which one would you go to? Unless there were some additional clue to help you decide (e.g. you remember your friend’s house is near the river)

![[Pasted image 20250708181620.png]]


we can put using namespace std::;
something like this to not type std::cout and instead only type cout 
#### Header Files
apart from normal cpp files(extension .cpp) we have files with extension .h

their purpose : propogate forward declarations 
we can form a header file like :
add.h 
> int add(int x , int y); 

and include it main.cpp or add.cpp by simply
`#include "add.h"`

this include simply copies the contents of file at that point 
*avoid including .cpp files*
*dont define varible etc or anything in header files only forward declarations*

btw we used <> for including iostream simply to tell the preprocessor that iostream is native library so look for this file in other path



now there will be errors if we declare twice something so whenever building header files make sure you put this guard
###### Header Guards 
![[Pasted image 20250708221702.png]]
better method 
![[Pasted image 20250708222011.png]]
