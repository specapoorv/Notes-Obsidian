Many machine learning libraries implement cross-correlation but call it convolution
so the convolution we think in sig sys its not the same

**sparse** interactions (same thing instead of feeding like thousands of pixel we feed representation of them, cause kernel size is smaller)

**parameter** sharing : in normal nn each weight is tied to that input, = tied weights, in cnn each kernel is used at almost every pixel because it slides 

**equivariant** representations : if input changes output also changes in the same way  f(g(x)) = g(f(x)) 
so its like cnn also gives us a sort of timeline (if you consider time on x axis its like) features appears as we go on x axis
and if we transalationally move the image it will just delay or produce early those features
> If you shift the input image, the feature map shifts by the same amount.
so Its translational equivariance, → **Convolution is equivariant to translation.**
![[Pasted image 20251031030936.png]]

now  parameter sharing is good like because we are storing fewer parameters then we will achieve statistical efficieciency = easier to train = less overfitting
like if we are detecting an edge that the same filter must slide over the whole image = parameter sharing 
but imagine all our images are aligned and cropped faces
now top part is always = eyes, theres no point in passing this kernel for whole image always 

Parameter sharing encodes a **prior belief** about the data:

> “The same local structure can occur anywhere.”

When that belief is wrong (because the input has position-specific meaning),  
we may need to **break the symmetry** — that’s why parameter sharing shouldn’t always be global.

now to break this prior we use
- Locally connected layer :
	You still use **local receptive fields** (like 3×3 patches).
	 But each spatial location has **its own kernel weights** — they’re _not reused_ across the image.
![[Pasted image 20260302182712.png]]

- region-specific parameter sharing
	like divide the input into zones that share parameters withing the zone but not globally

- spatial transformers/attention mechanisms
- learned coordinate encoding

but why break this prior? just for better efficiency?
![[Pasted image 20251031031639.png]]
![[Pasted image 20251031031650.png]]

like for eg in RF signal even inituitively i feel theres no reason to break this prior but 
![[Pasted image 20251031031839.png]]
However, the prior is not _perfectly_ true along the **frequency axis**:
- Different signal classes occupy **different frequency regions** most of the time.  
    (e.g. Zigbee channels are narrow and spaced, Bluetooth hops, Wi-Fi uses wide bands.)
- So features at 2.401 GHz and 2.483 GHz might mean different things.

If you treat the spectrogram as a 2-D image and convolve over both time × frequency with _global_ weight sharing,  
you’re assuming _same meaning across all frequency locations_ — that’s slightly wrong.

![[Pasted image 20250928013730.png]]

### Pooling
now equivariance was ok i shift the image i get different feature map 
but what pooling layer does is (like max pooling or global average pooling, L2 Norm of rectangular neighborhood) they make that layer translationally invariant to small shifts (depend on size of pooling kernel) 
this is very good because small shifts doesnt mean any big change we want to discard pixel perfect accuracy and just want say feature like ok eye is present on the left side obv if it shifts completely to right side then pooling wont affect it, exactly what we want

The use of pooling can be viewed as adding an inﬁnitely strong prior that the function the layer learns must be invariant to small translations. When this assumption is correct, it can greatly improve the statistical eﬃciency of the network

infinitely strong prior means we are forcing our assumption that small shifts doesnt matter (because in max pool or average pool you just take the best pixel discarding location)
![[Pasted image 20250928011456.png]]
RF spectrograms (or STFT/CWT outputs) often have **distinct temporal–spectral structures**:
- **Wi-Fi:** wideband bursts, specific timing patterns.
- **Bluetooth:** narrowband frequency-hopping pulses.
- **ZigBee:** 2 MHz channels, periodic bursts.
If you apply large pooling (say, 4×4 or 8×8), you risk losing **timing precision** — i.e. the relative spacing of hops or bursts, which are _defining_ features of these protocols.

So, for RF tasks:

- Small pooling (e.g., 2×2 or 1D pooling only along frequency) preserves structure.
- Or replace pooling with **strided convolutions**, which learn invariance instead of hardcoding it.
- Sometimes **no pooling at all**, especially in early layers, works better.

now what if we pool across different filters/channels 
- Example: suppose you have several filters that detect different **transformations** of the same pattern (like a vertical edge at 0°, 10°, 20° rotation).
- If you pool over their outputs (say, max), you get a feature that fires **if any of those transformed versions are present**.
That makes the feature **invariant to the transformation family** that those filters represent
- If filters are rotations of each other → pooling = rotation invariance.
- If filters are scaled versions → pooling = scale invariance.

![[Pasted image 20250928013747.png]]
also there are some nuances in treating different size of images in some architecture model has layers that pools independent of the size of image like it can handle any image 640 * 640 or 480* 480 etc = dynamic pooling


convolution net = Fully connected net but with an infnite prior in its weights that is no matter what the data says the parameter wont change and will only shift in space


one nuance is convolution and poolin can cause underfitting when our prior is wrong 
thaths why all layers having pooling isnt a good idea always

if say 
Your “images” are **time–frequency representations** (like spectrograms or scalograms).  
So there _is_ an underlying topology:
- The **x-axis** (time) encodes temporal sequence.
- The **y-axis** (frequency) encodes spectral content.
- Nearby points are correlated (e.g., spectral leakage, modulation sidebands).
That’s why CNNs are great here — they already encode:
- Locality (features like chirps, bursts, harmonics).
- Translation equivariance (signal patterns shifted in time/frequency are still recognized).

If you used an MLP on raw spectrogram pixels, it would have to _learn_ this structure purely from data, which is statistically inefficient — basically “discovering physics” that the CNN already assumes.
### variants of the basic convolution function

 - Temporal Convolution assumes local patterns repeat over time and capture oscillations like alpha or beta rythms
- Spatial Convolutions assumes corelation between electrodes, they learn which brain regions co--activate
- pooling assumes timing jitter shouldn’t matter
- dropout and normalisation handle variability and noise because EEG is low SNR and person dependent

|EEG Data Prior|CNN Architectural Element|Intuition / Rationale|
|---|---|---|
|Local temporal correlation|**1D Convolutions (Temporal kernels)**|Capture short-time neural co-activations — akin to detecting rhythms or bursts within milliseconds.|
|Repeating rhythmic motifs|**Shared convolutional weights**|The same temporal filter detects alpha or beta rhythms at any point in time.|
|Approx. stationarity|**Weight sharing across the entire time axis**|The same features are meaningful across epochs; no need for position-specific filters.|
|Translation invariance (phase jitter)|**Pooling / Strided Conv**|Small shifts in phase or latency don’t change the detected pattern.|
|Smooth spatial co-activation|**Depthwise & Separable Convolutions**|Learn local spatial filters across electrodes, while keeping cross-channel relationships independent.|
|Low SNR, high inter-subject variability|**BatchNorm / Dropout / Compact parameterization**|Regularization helps extract stable, generalizable signal components under noise.|
