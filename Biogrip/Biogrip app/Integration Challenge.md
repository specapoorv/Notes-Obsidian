- if we have trained the model correctly mostly the error would have low probability we can flag such errors as uncertain and maybe ask for confirmation or check with EMG data 
- we can form an ensmble of classifiers and do voting based system 
- also to deal with fatigue we will need to dyanmically change the threshold for trigerring the commands
- we can train a seperate meta-classifier for error prediction but this feels overkill
- we can also add other sensors like camera and pressure sensors to verify if say object is held and stuff


now there are lots of real world aplication for this 
like  for a paralysed or amputee user, 
we can also have work from home for workers that say use hands only or something 😂

the deploment errors are same like inter user variability, signal quality and noise, misclassification risks, system latency and synchronysing all eeg emg etc stuffs

