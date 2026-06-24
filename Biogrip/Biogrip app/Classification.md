# CNN

CITATIONS : 
1. https://www.researchgate.net/publication/369919894_Convolutional_Neural_Network-Based_EEG_Signal_Analysis_A_Systematic_Review#full-text -Rajwal, Swati & Aggarwal, Swati. (2023). Convolutional Neural Network-Based EEG Signal Analysis: A Systematic Review. Archives of Computational Methods in Engineering. 30. 10.1007/s11831-023-09920-1. 
2. https://arxiv.org/abs/1611.08024 -  EEGNet: A Compact Convolutional Network for EEG-based Brain-Computer Interfaces [Vernon J. Lawhern](https://arxiv.org/search/cs?searchtype=author&query=Lawhern,+V+J), [Amelia J. Solon](https://arxiv.org/search/cs?searchtype=author&query=Solon,+A+J), [Nicholas R. Waytowich](https://arxiv.org/search/cs?searchtype=author&query=Waytowich,+N+R), [Stephen M. Gordon](https://arxiv.org/search/cs?searchtype=author&query=Gordon,+S+M), [Chou P. Hung](https://arxiv.org/search/cs?searchtype=author&query=Hung,+C+P), [Brent J. Lance](https://arxiv.org/search/cs?searchtype=author&query=Lance,+B+J)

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
![[Pasted image 20250621192832.png | 400]]

# Extension

CITATIONS : 
1. Deep learning for motor imagery EEG-based classification: A review
2. An in-depth survey on Deep Learning-based Motor Imagery Electroencephalogram (EEG) classification
3. EEG-EMG FAConformer: Frequency Aware Conv-Transformer for the fusion of EEG and EMG
### 1
Usually, analyzing EEG signals encountered the curse of dimensionality problem arising from non-stationarity of signals, multi-channel recording paradigm, channel correlation, and the existence of noise and artifact

Li et al. [31] used the convolutional neural network (CNN) to classify MI signals. They first invested primary features by extracting the dependency of EEG channels and the temporal features as well. Then CNN is adopted for extracting high-level features
Alazrai et al. [13] applied Choi-Williams distribution (CWD) transformation on EEG signals to formulate 2D images as input to the cnn
Lu et al. [32] attained the frequency representation of EEG recordings using Fast Fourier transform and wavelet package decomposition WPD seperately for comparison then a *deep belief network* was trained using frequency data
Xu et al. [18] used transfer learning for training their custom CNN by using VGG-16 based pre trained CNN
Zhao et al. [33] proposed a multi-branch CNN for the classification of MI signals, the EEG data is applied to 3 seperated CNNs in parallel then do a voting based ensemble 
Tabar and Halici [34] suggested a deep network that is composed of CNN and stacked autoencoders (SAE) they used short time fourier transform to construct 2D images then features were extracted using CNN and then it was passed to SAE which classified it 

overall there are a lot of methods being used but most prevalent in deep learning are CNN based or hybrid with CNN
### 2
based on this paper they review 13 different CNN based models and the *leading model we can say is EEGNet which i have discussed above* other varients of EEGNet that are hybrids work even better
CNN-LSTM hybrids are also good but they can be outperformed by FAConformer which is a SOTA EEG-EMG fusion using advanced CNN modules 

so i will focus on explaining this architecture for now 
### 3
model structure is like this - 
- EEG Branch : complex and feature rich it is focused on removing noise and extraction
- EMG Branch : simpler, used residual block to encode EMG Features

##### EEG Branch
they used an *IC-U-Net module(autoencoder)* to denoise the data, to also enhances the EEG signal noise to ratio
then comes *frequency band attention module* 
> basically it splits the EEG into multiple frequency bands then applies a self attention mechanism to each band and also assigns adaptive weights

then *Multi Scale feature fusion module* comes, it applies several 1d convolutions to get temporal patterns 
then *ICSCM module* extracts features independentaly from each channel, this is better than normal convolutions because it capture unique channel dynamics 
then *SEBlock* asssigns differrent weights so we focus on only important ones

##### EMG branch
it only uses 1d convolution layers to extract features

#### Fusion Module
now here we have an *multi headed attention mechanism* to fuse both the EEG and EMG branches

performance = 62.5% accuracy better than CNN-LSTM (43.45%)

only problem in using this method is less data 

![[Pasted image 20250703150401.png]]


