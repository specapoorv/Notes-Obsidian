- printf() function is a variadic function = meaning it can take variable arguements
	![[Pasted image 20250912104704.png]]
	int x = 42;
	printf("%d\n", &x) wrong
	here it will fetch the memory address of x and will only take like initial 4 bytes or something because it is expecting int 
	note that it wont typecast it to int

	multiple argumenets example :
	int x = 42;2
	float y = 3.14;
	char * s = (char*)"hello";
	
	printf("x=%d, y=%f, s=%s\n", x, y, s);
	%s expects a pointer to the first character of the string thats why we did char* and then 

- scanf()
	scanf("%d %ld %c %f %lf", &a1, &a2, &a3, &a4, &a5); this requires pointers and not the exact variables because its going to store into them 

- what is const string & 
	it means a string datatype that is const (cant be changed) and we are passing only the pointer to it which helps because it wont make a copy of the string then 

- string n_temp; 
	getline(cin, n_temp);
	getline is a std library that reads an entire line from the input and stores it (stops are seeing \n)
	it always reads as string and to whatever varible we pass it to that must be string n tempt something

	int n = stoi(ltrim(rtrim(n_temp)));
	usually this removes whitespaces indentation etc everything from right first then left and then 
	*stoi* = read s to i converts string to integer (if it can obviosuly it cant convert five to 5 it only does string 5 to int 5) and if it was smtg like 5abc it will give only 5

**Dereferencing (`*`)**  
The `*` operator is used on a pointer to access the value stored at the address it points to.
`int val = 42;
`int *p = &val;  // p is a pointer that stores the ADDRESS of val
`cout << *p;   // prints 42 (value of val) HERE IT READS THE ADDRESS 
`*p = 100;     // modifies val through the pointer this is dereferencing
`cout << val;  // now prints 100`

pointers also has types and the type of pointer tells the compiler how many bytes to read/write and how to interpret those bytes
so when we did int* p it will go to the memroy address of val given by &val and then read 4 bytes from it 
if it was double* then it would have read 8 bytes

say we have a memory like this
Address   Bytes
1000      2A 00 00 00   (42 in hex, little-endian int)
1004      15 00 00 00   (21 in hex, another int right after)

now &val = 1000 and its an int
if we assigned a doule pointer
`double *p = &val;
then it reads 2A 00 00 00 15 00 00 00 (8 bytes total)
this will mostly be a garbage output like 5.88545e-319
