## Implicit type conversion
converting data from one type to another is called type conversion

implicit is when compiler does it automatically
explicit is requested by using a cast operator such as static_cast

we need to convert because for eg 
3 in int stored like this 0000 0000 0000 0000 0000 0000 0000 0011
3.0 in float stored like this 0100 0000 0100 0000 0000 0000 0000 0000

implicit conversion happens all the time 
interestingly when using a non-boolean value in an if statement it also gets converted into bool

### The standard conevrsions
