### Registers
high speed storage inside the processor 
![[Pasted image 20250131211306.png]]
general purpose registers contain either data or instructions
stack pointer register (R13) points to the top element of the stack for data
link register(R14) for return location for functions also for [[Interrupts]] 
Program counter(R15) points to the next instruction to be fetched from memory
*Data is inside RAM because we can change it and instruction stays in ROM because they are read only*

##### Special Registers
either we use program status register (PSR) it has 32 bits 
![[Pasted image 20250131213152.png]]
or we can use 3 different type of register which together makes PSR
![[Pasted image 20250131213426.png]]
N Z C V Q gives info about previous ALU operations
N = 1 ; if result is negative
Z = 1 ; if result is zero
C = 1 ; if carry  and unsigned
V = 1 ; if carry and signed
Q = 1 ; saturation , beyond the scope
T = 1 ; if thumb instructions
ISR_NUMBER = tells which [[interrupt]] processor is handling

PRIMASK SPECIAL REGISTER if = 1 then most interrupts and exceptions not allowed 
BASEPRI register defines the priority for executing software 

### SYNTAX
asm lang(ext = .s) has 4 fields ![[Pasted image 20250131220057.png]]
 operands specifies where to find the data to execute
 this is asm source code this gets converted to object code and all the files related to project get linked, and we can plasce this in ROM

#### Reading from and writing to memory , memory addressing
lets bring a constant value into register using immediate addressing mode, data is contained in instruction so as we fetch instruction we get data as well
so if we put 
MOV R0, #100 then 100 is encoded with instruction
MOV is used for immediate addressing but it can only contain 16 bits for 32 bits we need to use LDR

but LDR cannot encode data with instruction it stores them in ROM, progra counter points to where it is located and loads it into register

now lets store 100 value into a variable called stuff we defined earlier
for this 3 instructions will be passed
first to store 100 value in register R0 (by immediate addressing for eg)
second is to store address value of stuff in R1
third is to store R0 into R1 location
      **MOV  R0,#100      
      LDR  R1,=Stuff    ; R1 points to the variable Stuff  
      STR  R0,[R1]      ; Stuff=100**
      
*aligned access* is something idk

#### Logical Operations
ARM Cortex M takes 2 input 1 from register and other from register or constant, calculation is done bit wise
AND Rd, Rn, Rm ; this is 'and' operation b/w rn and rm result is stored in register Rd
if Rd is not provided result is stored inside Rn
example :
AND R0, R1, R2
R1 = 10101100 
R2 = 11010101
Result = 10000100  ; This is what will be stored in R0


*note adding S after op code activates the special registers so SUB wont tell us if result is negative but SUBS will tell us*

we have AND ORR EOR and BIC
BIC performs AND on Rn and inverted Rm (if 100 then inverted is 011)

lets see how to set a a pin of PORT F = 1 (high)
**LDR  R0,=GPIO_PORTF_DATA_R ;pointer to data register
      LDR  R1,[R0]               ;previous values  
      ORR  R1,R1,#00000010           ;set bit 1      
      STR  R0,[R1]      ; change output**
first line is loading address into RO
second is loading value in address R0
third is OR operation say if R1 was 00000000 then after OR it will be 00000010
similary if we did BIC instead of OR on R1 = 00000010 then it will turn back to 00000000 that is converting high to low
