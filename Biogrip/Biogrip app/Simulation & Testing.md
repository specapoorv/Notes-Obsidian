MuJoCO is a very good simulation software with very good physics and soft body simulation etc but i never worked with it and also its paid afaik

Gazebo with ros2 i use in anveshak  and thus i have better control over it 
we actually simulate our 6 DoF arm on gazebo only and it works pretty smoothly also its good if we wish to integrate multiple sensors or environment

for RL stack isaac sim and isaac gym are must because they are optimied gpu accelerated

to test for robustness in various scenarios we will have to simulate stuff like
reducing EMG signal over time simulating fatigue we lower signal to noise ratio or the amplitude itself
we should also augment the data such that there are fatigues so as to make our system more robust

we can test how well system is dealing with artifacts by injecting syntehtic artifatcs or add it in dataset too 

we can also do sudden signal loss so our model fallbacks to say hold pose or stops 
we can also figure out some sort of fallback on what to do when only EMG or EEG data is present 
