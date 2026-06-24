now in RL we have to maximise the reward obv, but many times we have to follow some constraints as well 
classical methods involve methods based on reward shaping or constraints on the loss function but this could become very hard 
other methods involve restricting action space but this can give suboptimal behaviour 

now we can go back and see Constrained Markov decision process (CMDP)
 a CMDP is like an [MDP](https://readingsml.blogspot.com/2020/03/constrained-mdps-and-reward-hypothesis.html#MDPs) except that there are multiple reward functions, one of which is used to set the optimization objective, while the others are used to restrict what policies can do

see MDP = (S, A, P, R, y) : states, actions, transition probability, reward and discount factor 
goal is to find a policy that maximizes expected discounted reward

now in CDMP we introduce cost functions 
each constraint has a cost Ci 

so we have to maximise the reward while our constraint must be under some threshold 
![[Pasted image 20251127070848.png]]
![[Pasted image 20251127070855.png]]

![[Pasted image 20251127071344.png | 1000]]
s6 is unsafe state
red path is without any constraints 
blue path is with action masking, that is you block actions and extract safe policy 
green is constrained Q learning

normal q learning update is (from bellman)
![[Pasted image 20251127072156.png]]
in constrained q learning you do 
![[Pasted image 20251127072212.png]]
just the action is restricted to SC(st+1)

so our target essentially changed now 

also optimal policy extraction is now 
![[Pasted image 20251127072340.png]]

talking about constraint
![[Pasted image 20251127072637.png]]
this is H-step future constraint expected return

now we can update this J like Q as well 

![[Pasted image 20251127072827.png]]
but if we look closely (idk how) this is H = 1 case 
for h > 1 case
![[Pasted image 20251127072851.png]]


so we update Q and J as we transition to states 

the safe set is 
![[Pasted image 20251127073612.png]]
actions that cause zero constraint violation in the next H steps 
![[Pasted image 20251127073823.png]]


![[Pasted image 20251127074107.png]]
till updating Q its normal only just the new thing is action is only from our safe set SC 
after that wr update  


