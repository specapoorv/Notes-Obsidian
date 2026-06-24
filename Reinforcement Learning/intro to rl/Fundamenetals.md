## Finite Markov Decision Process
agent takes actions At which  is recieved by environment which is used to produce a reward and a state at the next moment of time which is then passed back to agent for the next  loop
![[Pasted image 20250320152843.png]]
set of Actions agent can takes depend on state
rewards can be anything from the real number

dynamics of agent environment interaction is decided by a distribuiton function
![[Pasted image 20250320153408.png]]
this is the distribution function
that is it gives the probability of next state and reward given current state and action taken in it

so here it only depends on the last state and action not the history of action
called *markov property* 

![[Pasted image 20251023170526.png]]
in the above excerpt we are modifying our original Prob function and creating 2 other distributions for our convinienc
![[Pasted image 20251023170411.png]]


policy is the probability the agent will take each action when in a particular state $\pi\left( \frac{a}{s} \right)$
![[Pasted image 20250320153624.png]]
obv is the state changes so does the action probailities
if the policy involves no randmoness then only one action can be taken from each state 
that is $a = \pi(s)$ so policy is *deterministic*
![[Pasted image 20251023170921.png]]

>[!unified notation]
>there are 2 Rl problems they are either episodic or continuous, in episodic agent environment intereaction terminates at a special state called terminal state but the in continuous agent–environment interaction does not break naturally into identifiable episodes, but goes on continually without limit
>now T = infinity so if we define return like this $Gt = \sum(\gamma)^k*R_{t+k+1}$
>then it will be infinity as well so we need to fix this and we do it like this

![[Pasted image 20251023171842.png]]

we want a policy that gives a lot of reward
we want highest return , Gt = sum of all rewards
but we might want more wightage to sooner rewards than far off rewards we might get 
so we apply a discounting factor 
![[Pasted image 20250320153939.png]]
(we will study episodic cases only in down so the sum is till capital T only but we can do it till Infiniy as well if we consider terminal state to be _absorbing state_)

in an episode the loop terminates when we reach a special state called terminal state
we can then rerun through mdp for another episdoe
the Goal is to select the policy that maximises expected Return
![[Pasted image 20250320165333.png]]
lets say shade of red is a state and in each state agent can take up or down action
and say rewards can be -1, 0 or 1
so once we are in a certain state then with policy we will take an action
then we have a probability heatmap that tells us the reward we get for going in another state
![[Pasted image 20250320165715.png]]
(just watch the video here)
basically whats happening here is there is total 6 state and action pair, we go inside any one pair that is p(s',r | s,a) we lay down the s,a part or we choose a pair and then we get a distribution as a heatmap of (s',r) and there are total 9 s'r pairs

and what action take depends on the policy which gives the distribution of actions given a state

so we will get a trajectory looking like this
![[Pasted image 20250320165902.png]]
 so our return is rewards accumulated with discounting factor in a trajectory
 and goal is the average returns of all this trajectories
#### state value function
takes a state and returns a value which tell us the expectation of return given the agent is at state s and gives the action based on the policy
#### action value function
takes a state *and action* and returns a value which tell us the expectation of return given the agent is at state  *and is taking an action*
a policy is optimal if it achieve highest possible expected returns for all states
![[Pasted image 20250320170412.png]]

Exercise 3.12 Give an equation for vpi in terms of qpi and pi
solution :
![[Pasted image 20251023182416.png]]
now we can extend this
![[Pasted image 20251023182511.png]]
![[Pasted image 20251023182633.png]]
heres the proof of why both Expectations are equal 

# Bellman Equations for $v_{\pi}(s)$ 
lets say we have 5 states and select s0, now instead of describing whole MDP
at state s0 it can take wither left (to s-1 and s-2) or right (to s1 and s2) 
![[Pasted image 20250320171533.png]]
this means if we say select right then probability that agent will land on s2 with reward 0 is 0.9 and so on
and what action to take(left or right) is determined by policy 
say policy is like this
![[Pasted image 20250320171647.png]]
now the question is if we have the state values of all other 4 states can we determine state value of s0
![[Pasted image 20250320171809.png]]
here we are just doing like in normal probability
and we can see we are actually multipling action value function
with some algebra and manipulation using expectation theory
![[Pasted image 20250320171931.png]]
and we know Rt+1 and St+1 from the above distribution
now again as we did in above
we will multiply by their probability with their coresponding values 
![[Pasted image 20250320172303.png]]

so we will calculate V(s0)
in the end we can write V(sk) in recursive terms
![[Pasted image 20250327115823.png]]
so expected sum of current reward + discounted value of next state ^t9ksa7

### Bellman Optimality
the optimal policy gives the max state values and action value
so if we have optimal action value can we determine optimal state value of that state?
(q is action value)
![[Pasted image 20250320172532.png]]
think as an agent if we go left we will get on average a return of 19.1 
so obv right is better

that means if we are following optimal policy it will take right so
the state value or V* of s0 will be 21.3 
![[Pasted image 20251125134013.png]]

![[Pasted image 20251125134248.png]]

note these arent bellman eqaution we can form it using this grid 
substitute 2 in 1 and we will get bellman equation for state value that is for 1 state value we can find from all the state values 

similary for action value we can do the same thing

### policy evaluation

action agent can take is 4 neighbouring states
![[Pasted image 20251125134712.png]]
goal is to reach terminal state optimally 
now, first step is to randomly initialising state values except terminal state its 0

now we reassign all the state values by using bellman equation 
say this -0.1 we take 
![[Pasted image 20251125134902.png]]
its state value will be determined the other neighbouring state values 
so we do it from start say 0.4 to 0.2 and so on 
1 pass  = 1 sweeep and we repeat this until values of all states converges 

### Policy improvement
![[Pasted image 20251125135206.png]]


## Dynamic Programming
refers to algorithms used to find optimal policies in which we hve complete knowledge of the environment as an mdp
in other words we have access to ![[Pasted image 20250320171300.png]]
the distribution we talked about above

 

what we did earlier was first randomise the state values and give rewards at each state and we also knew a policy that is we have a probability value of taking action A provided we are in state S