after MM algorithm 
we want our change in policy to be less than some delta amount
![[Pasted image 20250329174629.png]]
lets see deep Q network part
![[Pasted image 20250329174939.png]]
max is just so we take bet Q value in a specific future state basically take best action
so target is the term multiplied by alpha
#### **Case 1: Q-Table (Tabular Q-Learning) – No Problem**

- If we store Q-values in a **table**, updating Q(s,a)**does not** affect Q(s′,a′)because they are stored separately.
    
- We update **one (state, action) pair at a time**, and previous values remain unchanged.
    

✅ In this case, no problem.

#### **Case 2: Deep Q-Network (DQN) – The Problem Begins**

- In DQN, we **approximate Q-values** using a neural network:
    
    $Q(s,a;θ)≈Q^∗(s,a)$ 
- This means that **Q(s,a and Q(s′,a′ share the same network parameters θ
    
- When we update Q(s,a)Q(s, a)Q(s,a), we change the network parameters θ\thetaθ, which affects **all** Q-values—including Q(s′,a′)Q(s', a')Q(s′,a′).
    

❌ This causes **instability**, because Q(s′,a′)Q(s', a')Q(s′,a′) is constantly changing while we’re trying to learn from it.


so when we updated our Q s a value then that changes the parameter theta which estimates Q values based on s and a and hence it changes estimate of Q s' a' based on s' and a' hence that changes the original Q s a
![[Pasted image 20250329180915.png]]


now lets relate this with Policy Curve
A policy curve is a function which  shows how policy behave accross different states, so it might show pdf of action for each state 
so policy curve is the actual function $\pi_{\theta}$ 
policy space = set of of all policy curves is a set of all posible polciies agent can take




why second order term for L is ignored in taylor seris exapnsion of L
why first term is zero 

![[Pasted image 20250401195603.png]]
![[Pasted image 20250401195504.png]]
![[Pasted image 20250401195539.png]]
this is just a norm suggesting that distance is non euclidean 

now this delta theta is under a delta if 
KL divergence Dkl (pi'/pi) less than epsilon
![[Pasted image 20250401195858.png]]
now we approxiate L and Dkl using taylor method
![[Pasted image 20250401195926.png]]
![[Pasted image 20250401200117.png]]
gT is just our derivative we did in (backlink see)


now this constraint is solved compltely in NPG
![[Pasted image 20250401200249.png]]
findinf inverse of F is expensive hence this is very slow

lets see [[TRPO]] and [[PPO]] does this

