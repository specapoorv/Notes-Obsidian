![[Pasted image 20250401211657.png]]
by lagrange multipliers


## PPO with adaptive KL penalty
![[Pasted image 20250401211829.png]]
we directly do sgd or any other first order optimizer to evaluate
and just update theta like that
 in trpo we used 2nd order optimiser = conjugate gradeint to approxiate the hessian F and then calculate theta from there
just we have to tune the beta to get reasonable results
so we relate beta to Dkl itself and say if its greater than some value of D reduce its value and so on
hence called adaptive penalty coefficeint

## PPO with Clipping
![[Pasted image 20250402071636.png]]
now we construct a new objective function not like previous algorithms 
![[Pasted image 20250402071707.png]]
this is basically if rt(theta) falls outside the range of 1-e to 1 +e it clips
![[Pasted image 20250402071835.png]]
clip function basically like floor function
any values greater than 1+e will become last value of L = at 1 +e and so on

so basically we are modifying our surrogative objective L
 
in the graph for positive advantages our red point is the starting objective 
so since positive A update happens normally using our L(theta) term only by any first order optimiser
now interestingly it says we are not bounding it by minimum when A > 0  i dont understand why
so even if rA (our L) is less than 1 - e A we dont clip it 
as r goes above 1 + epsilon 
since we take min of both values we select 1+epsilon A because obv its lower than L because r is greater than 1 + e

and in 1+e A no theta term so gradient is zero and basically we are saying to not update anymore
and we move on to the next mini batch of different samples
now in the paper they added an entropy bonus to ensure sufficient exploration etc
![[Pasted image 20250402074516.png]]


i**Feature Engineering:**

- If PPO gets a **velocity vector** or obstacle trajectory as part of the state, it can predict motion trends

- **Fast Obstacles:** If PPO has **no memory**, it reacts based on the latest frame(s).
    
- **Slow Obstacles:** PPO can learn to avoid obstacles that **move in predictable patterns**.
    
- **Unpredictable Obstacles:** PPO might fail if an obstacle moves erratically and is not observable in the state.
