in RNN we saw the vanishing and exploding gradient problem
![[Pasted image 20250402075615.png]]
this is a simple rnn
say we put 50 like this reccurent cells
and give weight as 2 to everyone
then our input would turn to input time 2 ^ 50
gradient decent explodes
and if it weight was 0.5 then gradient vanishes

lstm is designed to avoid this
we use 2 paths as long term memories and shrt term memories 

![[Pasted image 20250402080003.png]]
green unit represents the long term memory called cell state
it also has a multiplication and sum but no weights like in rnn and so it allows to flow without gradient problem

pink line called the hidden state represents short term memory
they have weights 

lets assume previous long term memory is 2
and short term memory as 1 
and input as 1
![[Pasted image 20250402080254.png]]
so it reduced the long term memory by little bit
if input was lie - 10 this values get more reduced
blue output is basically percentage of long term memory to remember
so this cell is called forgot gate

now our next cell combines short term memory and input to create a potential long term memory
we have sigmoid and tanh now 
![[Pasted image 20250402080620.png]]
this is called the input gate 

now with our new long term memory 
we create our new short term memory to pass it to next cell 
![[Pasted image 20250402080755.png]]
this is called the output gate
![[Pasted image 20250402080908.png]]
on day 1 and day 5
we need to predict day 5
we want the lstm to remember what happend on day 1
![[Pasted image 20250402081025.png]]
in all lstm cells same weights and biases are used just like rnn

