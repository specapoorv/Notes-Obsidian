traditional methods typically process the MI-EEG signal in three main steps: preprocessing, feature extraction, and classification.

Preprocessing: 
- channel selection (selecting the most valuable EEG channels for MI tasks)
- signal filtering (selecting the most valuable frequency range for MI tasks, this is ERD/ERS of sensorimotor rhythms mainly in myu(8 to 12 hz) and beta(18 to 26hz) bands),
- signal normalization (normalizing each EEG channel around the time axis), 
- artifact removal (removing noise from MI-EEG signals). The most-used method for artifact removal is independent component analysis (ICA)
- 
> 80% studies used all eeg channels in the data
> now a large portion of noise can be eliminated by filtering frequencies and taking only 6 to 35 hz  but 35% studies said 0 to 40 hz is better (as they wont interfere with ERD ERS etc) 


MI features extraction into 3 categories

-  temporal features
	 extracted in time domain at different time points during different segments
	 such as -  mean, variance, hjorth pararmeters, skewness
- spectral features
	frequency domain : power spectral density (PSD), FFT
	time domain : short-time fourier transform(STFT) and wavelet transform (WT)
- spatial features
	aim to identify features from specific electrode location 
	common spatial patterns (CSPs) - like sparse csp, stationary csp, divergence csp, probabilistic csp , filter bank csp(best) 

classifiers 
many like, naive bayesian classifier, LDA, SVMs, extreme learning machine (ELM)


these methods have various difficulties like 
- noises including biological artifact
- high dimensionality of EEG signals




### Input formulation(input data in dl methods)
![[Pasted image 20250721161030.png]]
#### Extracted features
  so extracted features we talked above its mostly same = get features put in DL models, basically feature vectors are fed into models
   most popular feature is CSP and its variants
  most of these features are fed into CNNs 
  other dl methods are also there  like LSTMs, Gated recurrent model (GRU), ELM, SAE, DBN and hybrid cnn lstm models, some new research have also used attention based methods 

#### Spectral Images
a spectral image is basically one axis can be time one can be frequency and pixel value is the amplitude of that wave

so we have time - frequency generated using Wavelet Transform (WT), STFT, Stockwell transform (ST), Quadratic time- frequency distrbution (QTFD)

another one is _spatial-frequency images_ = channel - frequency generated using FFT

now we can feed the time-frequency images from multiple channels as seperate images or create 3D images 

#### Topological Maps 
we have electrodes in 10-20 system, now a topological map takes the voltage at a specific time and plot them as 2d spatial image 
but we have only 32 or 64 electrodes say 
but cnns work on dense grid so we need more pixels so we do interpolation like bicubic to fill in the values between electrodes

so now we can do one topo map per time window and stack them as frames 
or one topo map per frequency band and in 3rd dimension put different frequency

## CNN Based Deep Learning
https://link.springer.com/article/10.1007/s00521-021-06352-5/tables/1
| Study / Ref         | Input Type                  | Feature Extraction / Representation             | Architecture / Model Details                        | Accuracy     | Notes                                              |
| ------------------- | --------------------------- | ----------------------------------------------- | --------------------------------------------------- | ------------ | -------------------------------------------------- |
| [107]               | Raw EEG signals             | None                                            | Lightweight CNN with few parameters                 | Not reported | Efficient model for different EEG tasks            |
| [71]                | Preprocessed (MI data)      | FBCSP (spatial features)                        | CNN model on FBCSP features                         | Not reported | Uses classical CSP-based pipeline                  |
| [65]                | Temporal-frequency images   | Wavelet Transform (WT)                          | CNN on time-freq images                             | **85.59%**   | On 4-class MI dataset [131]                        |
| [7]                 | Spectral images             | Spectral image extraction from EEG              | CNN model, real-time application in robotic control | **84.24%**   | Real-time robotic arm control                      |
| [108] (Amin et al.) | Raw EEG signals             | Multilevel CNN feature fusion                   | Multi-layer CNN + feature fusion using FC layers    | **74.5%**    | On BCI Comp IV-2a dataset [131]                    |
| [118] (Li et al.)   | Topological maps            | Fourier transform + spatial topological mapping | Very deep CNN on scalp-mapped topographic images    | Not reported | Uses frequency-domain topological EEG maps         |
| [67]                | Topological spectral images | Channel-wise spectral images + DML              | Triplet network (DML) + DenseNet CNN                | Not reported | Few samples (~120); strong performance on low-data |
| [54, 58]            | 3D Topological EEG maps     | Time-stacked 2D maps to form 3D EEG volume      | Multi-branch 3D CNN with parallel receptive fields  | Not reported | 3-branch model > 2-branch or 1-branch              |
| [90] (Wang et al.)  | Not specified               | Not specified                                   | CNN-based MI classifier                             | **92.7%**    | High performance reported                          |
| [109] (Dose et al.) | Not specified               | Not specified                                   | CNN model                                           | **80.4%**    | —                                                  |
| [110] (Tang et al.) | Not specified               | Not specified                                   | CNN model                                           | **86.4%**    | —                                                  |
