DQN suffers from instability because training data is highly correlated 
in supervised we need training data to be I.I.D = Independent and identically distributed for good results
also there are non stationary targets :
- The Bellman equation for Q-learning is:
    $Q(s, a) = r + \gamma \max_{a'} Q(s', a')$ 
- The target value **depends on the same Q-network being trained**.
- When updating Q, the **target values change too**, making learning unstable.



