what we did earlier was first randomise the state values and give rewards at each state and we also knew a policy that is we have a probability value of taking action A provided we are in state S
so suppose you are in state 1 and 80 percent chance you are taking action A 
so P (A/s) = 0.8 and P(B/S) = 0.2 
so if you take action A in State S then 80 percet chance its action A
https://medium.com/data-science/policy-iteration-in-rl-an-illustration-6d58bdcb87a7
so the transition porbability matrix is ![[Pasted image 20250321223106.png]]
![[Pasted image 20250321223128.png]]\
now we will intiialise some value to each state = V(s) and then do the bellman equation and calculate new V(s) as sum of all bellman equations and do this again and again until our greedy policy doesnt change

now we dont have ![[Pasted image 20250321223106.png]] that means we dont have the world model

so how do we continue in this model free learning

first we will run an episode and calculate our Gt or cumulative reward (with discount factor) 
then we will calculate new value function at each state 
like this we will take old value function and update it with this term
n is the number of steps
![[Pasted image 20250321224314.png]]
we have added the term R - Old Value 
because if Value was perfect that is the expected return by taking an action was very much correct then this term would be zero 

this is very inefficient because we have to play tons of games (trajectories) to get better
because we are assuming every single step is equally important for a best solution so if you played a brilliant game of chess but messed up at the end it would make state values of brilliant moves also very low and hence consider them equally bad


we can do the same for Q- Learning 
now we will do the same but for state action pair

# Temporal Difference learning
there is a finite difference of time between action or state cue an actual expected rewards
what TD says is there is an optimal time in past where this current reward is mostly correlated with the action i did (time = tunable parameter)
Monte carlo was every reward is equally important in getting the current reward

## TD(0)
  ![[Fundamenetals#^t9ksa7]]
 we can write our state value like this so when we are calculating expected we are considering all possible future states(depends on action) but we dont have this data now we only have a single trajectory
  ![[Pasted image 20250327121400.png]]
so we wont average out and calculate for a single trajectory only
so its actually estimate of the true value of the current state based on next state and immediate reward (talikng about  rk + yVold(sk+1) )
we will subtract old value function (which is the estimate of true value also)
and calculate the error and add it into the old value

so we had first estimates of value functions that is reward for being in that state
and when we actually reach that state we calculate our new estimate of total reward based on next state we will get (by looking at trajectory)
and we calculate the error and add that into our original estimate we had

visualisation:
watch at 3:27 
 ![](https://youtu.be/AJiG3ykOxmY?feature=shared&t=207)
 state value is the expected total rewards or gt after time t or state t
 since only 1 trajectory its not expected but simply the return
 ![[Pasted image 20250327144935.png]] 
 so g6 is the reward accumulated in the not highlighted version
 obv we are approximating this term because its a value function
 and that state must have been changed by this time so its the latest state value

now we know in model based methods the p(s',r|s,a) so we know what state to transition into   
but in model free we dont so we need Q values 
so we do the same except for Q now
![[Pasted image 20250327152614.png]]

### Q learning
![[Pasted image 20250327152933.png]]

 




![[Pasted image 20250321214643.png]]
so we will use averages to approximate v(pi)(s):
