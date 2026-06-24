# CNN
https://www.researchgate.net/publication/369919894_Convolutional_Neural_Network-Based_EEG_Signal_Analysis_A_Systematic_Review#full-text -Rajwal, Swati & Aggarwal, Swati. (2023). Convolutional Neural Network-Based EEG Signal Analysis: A Systematic Review. Archives of Computational Methods in Engineering. 30. 10.1007/s11831-023-09920-1. 

https://arxiv.org/abs/1611.08024 -  EEGNet: A Compact Convolutional Network for EEG-based Brain-Computer Interfaces [Vernon J. Lawhern](https://arxiv.org/search/cs?searchtype=author&query=Lawhern,+V+J), [Amelia J. Solon](https://arxiv.org/search/cs?searchtype=author&query=Solon,+A+J), [Nicholas R. Waytowich](https://arxiv.org/search/cs?searchtype=author&query=Waytowich,+N+R), [Stephen M. Gordon](https://arxiv.org/search/cs?searchtype=author&query=Gordon,+S+M), [Chou P. Hung](https://arxiv.org/search/cs?searchtype=author&query=Hung,+C+P), [Brent J. Lance](https://arxiv.org/search/cs?searchtype=author&query=Lance,+B+J)


cnn gives very good results and can works both as extractor and classifier 
Preprocessing raw EEG signals can improve the signal-to-noise ratio of EEG and the classification accuracy, but it is not necessary.

now we feed the cnns by making an image that in x there is time and in y there is channels and pixel values are just the potential eeg measured at that time for that channel
we can do preprocessing and then feed too

there are a lots of different architecture that are proposed for this but the main idea is to capture temporal and spatial features
to capture temporal features, 1D kernels (say 64 * 1) are applied on each channel's each signal along x axis the time
and to capture spatial features we do it along y axis vertically , that is at each unit of time convolve on all the other channels 

then we can apply batchnorm because eeg data varies a lot, relu for non linearity, dropout to add translational invariance, pooling etc
then we can have an fc layer and get our classification

so based on this key idea lots of architecture like EEGNet and DeepConvNet are proporsed 
EEGNet architecture is here :
> ![[Pasted image 20250621090253.png]]

now in some methods people have extracted features using CSP/Filter Bank CSP/ Contnuous wavelet transfer or Fourier Transform 

cnn + csp, accuracy was low
some researchers converted eeg to raw iages using STFT or CWT that is freq * time 
this give 2 % better accuracy then using CNN alone
some have designed multiple branching cnns, each branch focuses on capturing say temporal or spatial etc features then fuse their outputs or one branch has stft other cwt etc 

cnn + lstm/rnn gave good accuracy with low data and also use transfer learning 

some features captured by EEGNet
![[Pasted image 20250621090959.png]]


# LSTM
(Motor imagery EEG classification algorithm based on CNN-LSTM feature fusion network)

now there are various methods for using LSTM with CNN or even alone, even based on which layer LSTM is combined with CNN gave different results 
but in almost all architectures i read LSTM block had say 50 hidden units and their inputs is either same EEG data or feature maps from CNN the role is to capture Long-term temporal dependencies that is it sees the signal and how it evolves 
then their feature is fused and passed to fc layer
![[Pasted image 20250621192832.png]]


# Block Diagram
![[04. Flowchart.png]]

