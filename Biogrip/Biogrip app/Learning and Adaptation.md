EEG Variability
because of Skull thichkness, scalp conductivity and hair can also affect quality
and mental strategies are also different between users 
EMG Variability :
because of muscle mass, skin impedance etc 
and generally the variations are lot 

so Ml models cant actually generalise easily 

so a common and good approach is transfer learning that is pretrain on large dataset then finetune on small data taken from the user 

apart from this we can focus on *invariant feature learning* that is to train models to focus on task-relevant features via adversial loss 

apart from that we can do usual techniques for more generalisable models
like data augmentation to simulate variability, Z-Score Normalisation to reduce variance

now there are various experimental methods too which are proposed in papers like
Domain Generalisation 
`Domain Generalization for Session-Independent BCI_ (Han et al., 2021)_

basically in this paper they are trying to build a zero-calibration EEG classifier
but author also says a dataset with diversity would perform better on ERM (empirical risk minimization) method (i.e minimizing the loss function using any suitable optimizer across all the domains)
what they do is
> treat each subject's session as domain and train a model that can generalised to new unseen domains without seeing any of its data 
> and they train the same deep learning model in a different way 
> they use 3 different algorithms
> 
>  1. *DANN* : 
>   goal is to learn features that are inavariant across domains
>  (i couldnt understand internally how it works 💀, but it add a domain classifier = D alongside the label classifier = C now our feature extracter F is trained such that it must confuse D using something called Gradient Reversal Layer)
>  
>  2. GroupDRO :
>  in this instead of minimizing average loss (what we do in ERM) we minimize the worst loss that is only focuses on the domain that was the worst
>  .
>  3. Mixup :
>  here we create new data from like mixing say 2 samples from 2 sessions like x_new = λ * x1 + (1 - λ) * x2

but still ERM with a deep enough model(like ResNet1D-18) works better 


`toward consistency between humans and classifiers: Improved performance of a real-time brain–computer interface using a mutual learning system`
another method that claims to increase accuracy from 56% to 81% includes 
*Mutual Learning system* its like online finetuning
basically  here the model updates on real time after every with latest EGG
after each trial, real time feedback is shown to user using a progress bar (if say task is done correctly bars fill up) if not then more trials so more data for that task for that user and model updates itself with each trial ,
in a nutshell its finetuning while user uses the system, so better form of finetuning ig
![[Pasted image 20250621231517.png]]
