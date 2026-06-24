to understand how EEG works we will first need to understand what signals brain produce
https://medium.com/@s.abeera/decoding-the-brain-neural-oscillations-8f896d216822

brain waves are rythmic or repetitve neural activity in the CNS, brain waves observed in brain at all levels include 
spike trains (microscopic)
local field potentials (mesoscopic) 
large scale oscillations (macrscopic)
for network of neurons it originates either from synaptic interactions or time dependent activations of neurons in different regions of brain

## Microscopic
now in individual neurons we saw action potential and its because of ions concentration etc 
neurons can generate multiple action potential in sequence = spike train 
now we can distinguid group of neurons based on the avg frequency of firing 

now Neuronal excitability refers to how a neuron responds to input, how easily it fires and how often it fires when its simulated
there are 2 classes of neurons
- class1 neurons
	firing starts at almost 0 hz and then smooth increase in frequency 
	like the stronger i feel the intention to move the faster i fire
	found in motor cortex, sensory regions 
	so they basically encode detailed graded info like how much force how much intention

- class2 neurons
	these fire after input crosses a certain threshold and then fire in like 150 200 hz frequency 
	basically generate rythmic oscillations like theta gamma oscillations etc
	they are mostly interneurons they bassically help in timing coordination etc
	In the cortex:
	Fast-spiking interneurons** (Class 2) → inhibit pyramidal neurons at regular intervals
    This **rhythmic inhibition** sets the **beat** for pyramidal neurons to follow
	result: a **40 Hz gamma wave**, seen in EEG

## Mesoscopic
when the firing pattern of different neurons become synchronised and fire  in a rhythem a pattern, then their electrical field adds up called constructive interference and causes slow voltage fluctuations which is called  LFP 
only when they are firing in a synchronous manner LFP forms like each neuron fires 20 times per sec
#### Local field potential 
these are continuous slow changing voltages , 
represents synaptic activity in a local area
these get picked up EEG not small LFPS large LFPS
![[Pasted image 20250619121711.png | 500]]
its important the role of exciatatory(pyramidal) neurons they release glutamate and increase chance of downstream neuron firing, cortex has a lot of them 
inhibitory neurons (interneurons) release GABA and decrease chance of neuron firing they basically do the timing and balance job 
basically they create a rythmic cycle where they open the gate during which excitation is allowed

so for a small 100  neuron ensemble say 80 are pyramidal 20 are interneurons and they all are densely interconnected
now comes an input exciting the pyramidals which excites interneurons they release gaba inhibiting the pyramidals for some time input was always coming just pyramidals was not able to excite because of gaba then inhibition wears off they again excite which excites interneurons and so on making a brain wave

## Macroscopic scale 
now theres a structural connectom between different regions of brain (axonal connections) so there is basically a rythem in different parts of brain too 
like thalmo-cortical lopp and fronto-parietal loop
- During motor planning:
    Parietal cortex encodes intention + spatial map
    Motor cortex prepares execution
    they sync via **beta or mu oscillations** (e.g., 10–30 Hz)
    A **feedback loop** (frontoparietal) ensures both areas:
    Fire in sync and Know _when_ and _how strongly_ to act
now what eeg does here is itcapture differnt rythms in different parts of brain and for each intention there is some differences like mu rythm when planning 

## How EEG works now
*EEG* is a method of tracking neural activity in brain via placement of electrodes on the scalp, it doesnt deliver electrical energy and only records brain's natural electrical activity. its non invasive
electrical signals are measured as the difference in voltage between 2 electrodes (one is reference for all the electrodes mostly) so measuring the activation of a specific brain region requires placing electrodes as close as possible to that area
now, EEG based BCI systems rely on  detecting changes in brain patterns caused as response to some mental command 

how EEG works:
brain has billions of cells , half neurons half glia cells, neurons are densely interconnected via synapses, any synaptic activity generates a subtle electrical impulse = post synaptic potential , when thousands of neuron fire in sync they generate an electric field strong enough to spread through bone and tissue

eeg records it then sent to amplifier because fluctuations are very small

Normal EEG waves:
characteristic electrical patterns observed in brain's activity 

- delta waves:
	slowest EEG waves with a frequency of 4 Hz, typically seen in deep dreamless sleep

- theta waves:
	range - 4 to 8 Hz, typically in children and drowsy adults, light sleep or deep meditation
	
- alpha waves :
	8 to 13 hz, person is relaxed and calm but alert
	
- beta waves :
	13 to 30 hz, active analytical thought, when engaged in problem-solving etc

- gamma waves :
	 higher that 30 hz , whe recalling memory cognitive functioning etc, perception conciousness

by interpreting which areas of cortex are responsible for processing information at a given time 

areas of brain and what they do :
Occipital Cortex : visual processing centre of brain, located in rearmost portion of the skull, all the things we see are processed here although there are some pre processing etc too

parietal cortex : 
a region in parietal lobe (1 of the 4 main lobes) part of our cerebral cortex responsible for higher order functions like thought language planning etc
for integrating information from external(like visual and auditory) and internal sensors(proprioceptive feedback - the sense of body's position and movement for ege even when our eyes are closed we know where our hands is ) and 
basically merging all the information and creating a spatial map 

so basically it is involved in spatial awareness and navigation, helps us understand where objects are in relation to our body calculating distance and arm angle etc

also object recognition happens by temporal lobe, parietal lobe deals with how to interact with it, like how wide should your fingers be etc


sub regions i the parietal cortex : 
- **Posterior Parietal Cortex (PPC)** – integrates sensory input with motor plans.
- **Superior Parietal Lobule** – involved in spatial orientation and motor control.
- **Inferior Parietal Lobule** – involved in perception, mathematical reasoning, and even aspects of language.
PPC combines visual info, proprioception and motor intention basically it encodes movement goals so we can grab alpha supressions, beta rythms, event relatied potentials like P300, motor imagery induced desynchronization allowing us to decode high level intention 

Earlier models said:
- **Motor cortex** = execution
- **Parietal cortex** = planning only

But newer research shows the **posterior parietal cortex (PPC)**:
- Encodes the **goal of a movement**
- Tracks the **state of execution**
- **Updates intentions** mid-action if the environment changes
Example:
> If you're reaching for a cup and it moves, PPC activity **shifts dynamically**, adjusting the target _even before the motor cortex fully updates_.

> This means we could potentially use **reward-related EEG markers** (like amplitude of P300 or attention modulation) to improve control systems via **reinforcement learning**.

## How EMG works now
NCS measures the flow of current through a nerve before it reaches a msucle
an EMG measures the responds to the muscle to electricla activity and how much electrical activity a muscle contraction produces
signals originate in brain, travel down your spinal cord, through your motor nerves and to your muscles
ore than one electrode is needed because EMG recordings display the potential difference (voltage difference) between two separate electrodes. Limitations of this approach are the fact that surface electrode recordings are restricted to superficial muscles, are influenced by the depth of the subcutaneous tissue at the site of the recording which can be highly variable depending on the weight of a patient, and cannot reliably discriminate between the discharges of adjacent muscles.
EMG signals are essentially made up of superimposed motor unit action potentials (MUAPs) from several motor units. For a thorough analysis, the measured EMG signals can be [decomposed](https://en.wikipedia.org/wiki/Wavelet_transform "Wavelet transform") into their constituent MUAPs. MUAPs from different motor units tend to have different characteristic shapes, while MUAPs recorded by the same electrode from the same motor unit are typically similar. Notably MUAP size and shape depend on where the electrode is located with respect to the fibers and so can appear to be different if the electrode moves position.

1 motor unit = 1 motor neuron + all the muscle fibers it innervates
what happens is neuro fires an action potentil down its spike reaches the neuromucluar junction of each fiber it controls at each junction acetylcholine 
releases which depolarises muscle fiber membrane by opening the gate causing na+ to rush in if this is large it results in triggering an action potential along the membrane called muscle fibre action potential 
now MUAP is muscle unit action potential, when many simultaneous muscle fibre spikes

EMG records the voltage differece on the skin near contracting muscle 
but here we dont have the rythem like brain waves we just have stochastic noisy bursts in time domain
in frequency domain (if we do fourier transform) 
as muscle fatigues emg signal power spectrum shifts to lower frequency 

# Sensor Fusion
now eeg provides intention or command level information, emg gives confirmation of execution fusion allows resolve ambiguities in either signal 
and there are various paper that claim to have better accuracy with fusion (like http://dx.doi.org/10.1109/TIM.2025.3553249) 


|Brain Property|Data Regularity|Modeling Prior|
|---|---|---|
|Synchronous neural ensembles|Local temporal correlation|Local receptive fields|
|Rhythmic oscillations|Repeating motifs|Convolutional weight sharing|
|Stable short-term state|Approx. stationarity|Shared filter weights|
|Phase jitter across trials|Small timing shifts shouldn’t change meaning|Translation invariance|
|Smooth spatial fields|Neighboring electrodes co-activate|Spatial smoothness|
|High noise & inter-subject variance|Low SNR|Robust, regularized features|

