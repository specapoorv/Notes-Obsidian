PPO what trpo did, is a policy gradient method in which an optimization function was introduced 
so we have to optimize this given a reward signal


now if we had a lot of maps we could have just trained using supervised learning and our model would have converged pretty well to a n optimum
but in reiforcement learning training data that is generated is itself dependent on the current policy that, because agent is generating its own data while interacting with environment
so this causes a lot of instability problems
PPO is a policy gradient method and unlike dqn that can learn from stored offline data, ppo learns online 
that means it doesnt use a replay buffer to store past experieences but instead it learns directly what the agent encounters in the environment 
