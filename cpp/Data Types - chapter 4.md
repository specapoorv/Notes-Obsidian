- void 
	means no type = type declared but not defined 

bool:           1 bytes
char:           1 bytes
short:          2 bytes
int:            4 bytes
long:           4 bytes
long long:      8 bytes
float:          4 bytes
double:         8 bytes
long double:    8 bytes

bool is byte lol because memory addresses points to a particular byte only 
float double etc are for decimal values
now this dataypes depends on machines for some they store int as 2 bytes etc thats why we have 
##### fixed-width integers and size_t
![[Pasted image 20250708231711.png]]

cpp has implicit type conversion (automatic)
but we can also do explicitly = static_cast
![[Pasted image 20250708232703.png]]
if we had done 
double b = a; that would have also done the same automatically
![[Pasted image 20250708232821.png]]
