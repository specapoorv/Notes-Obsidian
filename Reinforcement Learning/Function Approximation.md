problem in previous RL methods was generalisation
if an agent only visits a minuscle subset of all sets how should it generalise that experience to select high rewards action in remaininig states
now this is ML domain we can do this whole problem using ML basically
but there are some problems 

so here we want a function of V depending on W (some parameter)
now any change in W will change all states V
so we need a W that minimises value error
![[Pasted image 20250327155706.png]]
myu tells us how much we care about each state again a distribution
(it can be proportional to time policy spends on each state)

but we dont know the true value of V
but we can approximate it using neural network(Deep Reinforcement Learning such as deep Q networks) or linear function approximation or random forests basically supervised learning = U(t)
and then we apply gradient descent to get better W
![[Pasted image 20250327160248.png]]

lets see how to choose the target
#### Gradient monte carlo
Ut= Gt
