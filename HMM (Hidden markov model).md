https://youtu.be/fX5bYmnHqqE?si=UajbMGEynt_LRRg6

![[Pasted image 20260111215109.png]]
2 matrix 
- Transition matrix is if on t=0 some state H then on t=1 what state will it go and the subseqeunt probability stuff
- Emission matrix is given state H, S what will be the observation probability

now the hidden states is H and S
R, G, B are the observable states

now we see for 3 days and she wears Green then Blue then Red so since we know the 2 matrix we can form some stuff

ok so basically we want to maximise probability of hidden states given observables 
![[Pasted image 20260111221012.png]]
and since probability of observable is constant as in it doesnt just randomly change what we observed is true with 100 percent probability(lil incorrect)
You can drop P(O)P(O)P(O) because it’s a **constant with respect to S**, not because observations are “100% true”.

so we can just maximise joint probability of P(S, O)
![[Pasted image 20260111220514.png]]
now we can just write P(S, O) with conditional probability as top thing 
then with HMM asumptions we can just write that Prob of colour on day 3 is only dependent on mood of day 3
and in transitio n probabilt p(m on time t) depends on m on time t -1 only  (markov assumption)

so then the next thing the bottom green one it reduces to everything 

then you  just put all possible sequences like sad sad happy, happy happy happy so on and find probabilities 
the one which gives the max one is the most probable sequence of her mood which was hidden 


ok this was simple to bruteforce but with M hidden states and L observed states we will have M to the power L times we have to calculate probability 

# Forward algorithm
## Viterbi algorithm 
