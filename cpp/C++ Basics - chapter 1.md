**compiler** : translates cpp to machine code but not full program yet just object code
main.cpp -> main.o

**linker** : 
resolves function calls, finds global variables, links in libraries, produces a final executable (main.out or main.exe etc) 

then **loader** takes the out file and runs during runtime 




we use iostream library for console

for printing use this 
std::cout << x << "\n";  >>
\n will insert a new line 

to store a value taken from console we use 
std::cin >> x;
note here first we have to define the variable x 
![[Pasted image 20250708141418.png]]


a variable is an object with name 
in cpp we dont explictely define the memory where to store the variable instead we define an object and compiler figures out where to store it in stack 

we just need to give the data type of variable 
and variable stores the data in it 

we can also define a pointer that basically stores memory address of that variable 
so 
```
int x = 5;
int* y = &x;
```
x is a variable with tha datatype int that has stored the number 5 in the stack somewhere
y is a pointer that basically has the memory address stored of x stored inside of it 
std::cout << x;    // prints 5
std::cout << y;    // prints address of x (like 0x7ffe...)

we can define multiple variables like 
int a, b;
and so on 
#### variable assignment and initialisation
`=` is called assignment operator and we can assign value to variable with it 
`==` is equality operator which is used to compare if right hand value and left hand variable is equal

so int x; // defining a variable 
and x = 5; assigning value

**variable initialisation** : we can provide an initial value to an object while defining too
int x { 5 }; // like this

there are 5 common types of initialisation 
> ![[Pasted image 20250708140609.png]]

list initialisation is the best right now 
int a = 4, b = 5; // correct: a and b both have initializers
int a, b = 5;     // wrong: a doesn't have its own initializer

theres something called [[maybe unused]*]  attribute too  


#### Uninitialised variable 
unlike other languages 
When a variable that is not initialized is given a memory address to use to store data, the default value of that variable is whatever (garbage) value happens to already be in that memory address!

so int x; means uninitialised
