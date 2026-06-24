# EEG Preprocessing 
https://neuraldatascience.io/7-eeg/erp_filtering.html

the skull is such a poor conductor of electricity, the amplitude of EEG signals recorded from the scalp is very small. In contrast, the amplitude of signals from noise sources — especially from the muscles and eyes — are often an order of magnitude or more larger. Thus if we fail to remove these known sources of noise from the data
We commonly refer to particular types of noise from known sources as **artifacts** in EEG.
like eye blink artifact because blinking causes muscle to move hence the MUAP?
another one is line noise this also causes EMI because the line voltage that is the AC current through outlests also oscilltes at around 50 60 hz depending on the country

now we know after fourier transform we have a bunch of different frequencies data
only in 1 to 30hz data matters 
some low frequency noises coming from the movement of head and electrode etc are called slow drifts in EEG 
high frequency noises usually come from emi or muscle contractions
so we can filter these out they overlap in 1 to 30 hz region but not that much

generally the amplifier will contain a *analog low pass filter* to prevent aliasing called Online filtering, before the signal is digitalised(sampled) we pass it through hardware filter like an rc circuit then passed to ADC where sampling happens


### Aliasing
suppose our eeg data was recorded every 2 ms that means the sampling rate was 1/2ms = 500Hz
that means a wave of 30 Hz(1/30 = 30 ms for 1 cycle) so we can record 15 times inside 1 cycle that lasts 30ms
now imagine another EM noise at 1700Hz = 0.05 ms per cycle
so sometimes we will see peak , somwhere in between or trough etc and connecting the dots will give us a significantly low frequency signal 
![[Pasted image 20250619231925.png]]
and the highest frequency that one can accurately record at a given sampling rate  is called nyquist rate. usually 1/2 or 1/3 of sampling rate 
so like anything above 250hz would alias for sure


then we basically do sampling then do a 
band pass filter : removes slow drift + high-frequency noise 
notch filter : to remove powerline interferences (50/60 Hz)


## Artifact removal
artifact is any noise whose source we know like eye blinks, muscle contractions etc

### Eye Blink 
they are generally 10x as large as ongoing EEG
![[Pasted image 20250620003237.png | 500]]
because it originates in eye so picked up most by prefrontal electrodes fp1 fp2 etc

### Eye movements
neurons in the retina forms like a dipole and as eye moves these dipole changes so its detected by EEG 
when eye moves left or right, eeg electrodes potential will increase on one side of the head 

### Muscle contractions
these are generall high frequency but in range of 20 40 hz too so wont be removed from band pass filter

## ICA
it is blind source seperation algorithm that is it can seperate a complex signals into mathematically independent components
a good analogy is if we have 2 persons and a fan in a room with one mic all voices will be mixed and hard to separate but if 3 mics then all 3 will record stuff with differnt degrees we can use ICA here and separate easily then
so max number of ICA components we can have is = total number of electrodes
(in practice its usually lower and we can set it too)

so how to apply ICA
1. filter the raw eeg data
2. segment data into epochs
3. pre clean data using MNEs Autoreject function 
	 sometimes people sneeze or scratch heads or other things creates large artifacts or large amplitudes (greater than eye blinks etc) based on the distribution of variances accross the data set this function rejects any channel(like pz p3 p4 etc)  or epoch that exceed the threshold

	 what we do now is not remove the artifacts by autorejcet instead mark them then we remove them using ICA only then rerun AutoReject to final cleanup 
	 ![[Pasted image 20250620170155.png]]

so finally our ICA components are a signal that varies over time and its intensity varies on different regions  red is postive and blue is negative 
![[Pasted image 20250620170418.png]]
like we can see now ICA000 is eye blink and ICA002 is eye movement 
with some more data from raster plot, variance etc we can see what is noise and what signal is important
### little bit about ERPs
ERPs are short segments(called Epochs) of EEG data that are time locked to particular events 
and averaged too like we  chop the data whenever we say a finger is moved to press button so we can see what patters of brain activity occurs in response to those events
EEG is a challenging technique both because the data at any electrode typically reflects activity of many distributed brain areas, and because the data are contaminated by many noise sources
because the skull and cerebrospellum fluid is conductor of electricity 
so we take a lot of data and average out to get some better data.
actually the Signal to Noise ratio (SNR) increases roughly with the square root of trials
actually the number also depends on how big the signal is, small signal requires more trials

#### Signal reliability check 
we show a stimulus and record for n times 
then we divide it into odd and even trials (1,3,5 in 1 group 2 4 6.. in 2nd group)
then we average out both groups and plot them against each other
now both groups average should look similar if they do then thats the signal 

now ERPs are recorded for motor responses we record it before the onset of stimuli
![[Pasted image 20250620123515.png]]


# EMG Preprocessing
(Tutorial. Surface EMG detection, conditioning and pre-processing: Best practices Author R. Merletti, G.L. Cerone)

now EMG signals are stochastic and doesnt contain rythmic oscillations 
so common sources of noises are 
1. Motion Artifacts
	caused by electrode movement etc, it appears as low frequency drifts
2. Power Line Interference
	 same as EEG
3. Cross-Talk
4. Skin Impedance

so most of the things are common with EEG like bandpass filter, notch filter, artifact rejection

but here we also need to do Rectification that makes the signal unipolar which is necessary for RMS computation and other feature extraction steps the we will just do epochig maybe do signal reliability check too and pass it to classifier


