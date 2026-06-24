![[Pasted image 20250328212638.png]]
5th neural network takes the input state and give us a probability distribution of actions which then agent uses to take an action based on policy = Deep RL
![[Pasted image 20250328212811.png]]
a trick up our sleeve is this
![[Pasted image 20250328212920.png]]
we do some math (see copy 
and our final optimisation function is 
![[Pasted image 20250329132840.png]]
why we did the log trick was because now all the states and rewards probabilities (pi) are in summations and not multiplications
so if they escape the exploding/vanishing gradient problem that happens when some terms in multiplications are closely related together
and here since states are closely related they can pose this problem
![[Pasted image 20250401192755.png]]

also our policy gradent we got was in terms of expectation and we did sampling (no need to go through all trajectories)
number of trajectories is batch size

![[Pasted image 20250329133014.png]]
now montecarlo plays out whole trajectory and then calculate the rewards, it has no bias but high variance 
and variance hurt our neural network optimisation
One sampled rewards may want to increase the log likelihood and another may want to decrease it. This hurts the convergence. To reduce the variance caused by actions, we want to reduce the variance for the sampled rewards

now increasing the batch size also reduces variance, in REINFORCE (batch size = trajectories)
increasing trajectories mean reducing variance (law of large numbers)

we can add baseline to reduce variance (`see video here and add notes)

we should also add causality that is future actions rewards only matter (see video here too)

reward discounting also reduces variance

### GAE
At = Qt - Vst

![[Pasted image 20250402084922.png]]
![[Pasted image 20250402084934.png]]
we update the crtic using MSE loss
### Importance sampling
(add shailesh's photo)
on - policy learning has poor sampling efficiency we need to calculate the whole process again for next update
we can calculate the estimated expected rewards from previous policy so we dont need to recollect new samples 
![[Pasted image 20250329134706.png]]
(see copy for proof)
again there;s a chain of multiplication so we need to rewrite the J

![[Pasted image 20250329134748.png]]
we need to constraint how far the policy change is accurate enough for our estimated expected rewards thats why we cut that 2 P terms
![[Pasted image 20250401195248.png]]
how this happens in [[NPG]] 
