### Complimentary strand generator 

first i started with assuming dna will be a list of bases, and just iterated through it and with if else loop just generated

then i realised (asked gpt) that we can create a **hash map** and just use it as lookup table 
because hash lookup is O(1)

then i just used **list comprehension** to make it elegant

then i made function to deal with string datatype and used the same hashmap

finally i created a function that deals with both, 
in cpp you usually do function overloading (polymorphism)
but in python we have to use 
`isinstance()` method this checks the dataype basically, and then based on the datatype just write the corresponsing function
![[Pasted image 20260220092238.png]]
i came across raising errors as well so used them too

this also checks if the string is composed of ATGC only or not, and if empty string it returns empty only

then for unit tests, i used **assert** which is pythonic way of testing it seems

basically it is simple only, you just write the expected output with assert if its not like that you can have your string to tell that ok this test failed


### Primers_generator
this also checks if dna single strand is either str or list 

then it just does simple slicing and returns them 

same sort of unit tests style
![[Pasted image 20260220112824.png]]


### PCR Loop
ok so first i wrote the function of getting our region of interest strand

there are 2 cases in it as well so it finds both normal strand and its compleemnt strand ROI

for case 1 its simple, start from forward primer, end at reverse_primer_complement
and i am using `find(`)  method to find it, instead of doing a for loop
then i just add the len(primer) because in PCR primer is also included in amplification

for case 2 , we start at reverse primer, but while slicing i just slice from end to start because it will find the forward_primer_complement first

now in PCR Loop
we first make compleemnt of the given strand and then add both of them in current_strands list

![[Pasted image 20260220112852.png]]
(just a cautionary if roi_strand is None then it will loop to next one)

then we iterate over current_strands list, get ROI using the primers and then make new_strand using the above defiee complimentary_strand_generator

and just cycle it

### dna_to_rna()
first function is with a for loop, other one is using pythons inbuilt `replace()` functionality
![[Pasted image 20260220112952.png]]


### Codon_table
first i defined codon table like this 
**key = amino acids, value = codons**
because there are more codons 

but this is very **inefficient** because then later you will have to loop in the values of codon table, find the correct codon then find its key , so there is no **hashing** being used

instead you already have a **codon use it as a key to find the correct value**

and its allowed for value to be same accross multiple keys

### get_codons
slices like i , i+3 
if len(codon) is 3 appends it otherwse ignores it 
because if i is 10 and len of strand is 11 
then i+3 = 13 but still python will let it work

![[Pasted image 20260220113020.png]]


### count_start_codons
simple for loop and a count timer
![[Pasted image 20260220113009.png]]


### translate rna
now here first we loop in codons_from_rna
then the moment we find start codon, we turn the flag `translating` as True 
and it goes in the other if condition 

then it takes in the start codon, and goes in the if translating loop

now initially i was checking like this
if codon in codon_table.keys()
	add protein, else add NA

![[Pasted image 20260220113039.png]]

but we could just use **.get()** and it returns None if doesnt find anything 
if i did
amino_acid = codon_table[codon] it would have returned key error if tehre was no codon as given

so we **handled it clearly** with .get() method
 
just check if theres None or Stop


### final test run all() function
then theres just final string that i guess tests all the stuff

just runs all and does in a sequence showing the usaeg of all functions and the assignments requirement

