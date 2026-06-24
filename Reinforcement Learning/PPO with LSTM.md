![[Pasted image 20250402075115.png]]
PPO is susceptible to the short-sightedness problem, as it relies exclusively on the current state for decision-making processes. To address this limitation, this paper proposes a novel approach that integrates the long short-term memory (LSTM) network with PPO.

in the LSTM architecture
our state vector is the input to lstm as any neural network 
but the output of action we get is not through vanilla neural net but through lstm cells

