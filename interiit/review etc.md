https://arxiv.org/pdf/2202.09777
why cvnn (complex valued neural netowrk) is better 


https://arxiv.org/pdf/2105.09063
![[Pasted image 20251031160836.png]]
![[Pasted image 20251031160856.png]]



you can even use constellation diagrams to feed into CNN
![[Pasted image 20251031070135.png]]

this is a research paper that uses both stft and cwt https://www.mdpi.com/1424-8220/23/19/8079?utm_source=chatgpt.com

![[Pasted image 20251031152757.png]]
see what rayleigh fading is 

kim et al (a very prominent research paper):
https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=9462095


If your classifier (CNN, LSTM, LCNN, etc.) is to **distinguish between modulation types or protocols (Wi-Fi, ZigBee, etc.)**, it must **generalize** across different channel conditions:
- **Flat fading:** All frequencies attenuated equally.
- **Frequency-selective fading:** Different frequencies attenuated differently.
- **Doppler shift:** From motion, causes time variation.

**Rayleigh fading** thus defines how the signal _actually looks_ to the SDR in real-world data your CNN will see these channel-induced distortions as variations in the I/Q or spectrogram features.

- Data is often processed in **frames** — e.g., 128, 256, or 1024 complex samples per example.
- **Frame extension** means **increasing the number of time samples (context)** fed to the network

Why it matters
- Fading can last over multiple symbols (time correlation).
- If your model sees too short a window, it might misinterpret a temporary fade as a modulation feature.
- By **extending frames**, you let the model observe the _temporal evolution_ of fading, improving robustness.

In some papers, “frame extension” also means **concatenating adjacent frames** to capture inter-frame dependencies (helpful for LSTM/CNN-LSTM hybrids).


(study residual nets)


DCTF :
Deep learning based rf fingerprint identification using differential constellation trace figure
![[Pasted image 20251031171351.png]]
he key idea is to represent the **physical-layer device imperfections** (e.g., oscillator drift, I/Q imbalance, phase noise, PA nonlinearity) in a way that’s _visible_ to a CNN — i.e., to make the invisible hardware “signature” become a learnable **visual pattern**.

DCTF represents represents **intra-symbol and inter-symbol differential trajectories** in the I–Q plane — essentially, **how the constellation _moves_** rather than its absolute shape.

so its not really useful for us but it can classify what kind of wifi standard probably?



some stuff about datasets
good lit review https://www.sciencedirect.com/science/article/pii/S1051200422002676

![[Pasted image 20251031172549.png]]


 CNN models taking inputs of raw I/Q signals, which are the results of multiple [processing modules](https://www.sciencedirect.com/topics/engineering/processing-module "Learn more about processing modules from ScienceDirect's AI-generated Topic Pages") through the RF chain coupled with channel effects, if fed into the model directly, would miss important characteristics that could be easily extracted by classical signal [processing methods](https://www.sciencedirect.com/topics/computer-science/processing-method "Learn more about processing methods from ScienceDirect's AI-generated Topic Pages"), e.g., high-order cumulants, spectrum images, and [constellation diagrams](https://www.sciencedirect.com/topics/engineering/constellation-diagram "Learn more about constellation diagrams from ScienceDirect's AI-generated Topic Pages"), 
 etc. Combining traditional FB-AMR methods with CNN models has shown significant potential to overcome such limitations. For example, a short-time discrete [Fourier transform](https://www.sciencedirect.com/topics/neuroscience/fourier-transform "Learn more about Fourier transform from ScienceDirect's AI-generated Topic Pages") is used in [[85]](https://www.sciencedirect.com/science/article/pii/S1051200422002676#br0850) 
 to transform one-dimensional radio signals into spectrum images, and then a [Gaussian filter](https://www.sciencedirect.com/topics/engineering/gaussian-filter "Learn more about Gaussian filter from ScienceDirect's AI-generated Topic Pages") is added to reduce noise. The proposed SCNN model has achieved better recognition accuracy than the benchmark CNN1 [[51]](https://www.sciencedirect.com/science/article/pii/S1051200422002676#br0510) models, demonstrating the effectiveness of this strategy.
 The Bispectrum-Alexnet method proposed in [[38]](https://www.sciencedirect.com/science/article/pii/S1051200422002676#br0380) feeds the CNN with [amplitude spectrums](https://www.sciencedirect.com/topics/computer-science/amplitude-spectrum "Learn more about amplitude spectrums from ScienceDirect's AI-generated Topic Pages") of bispectrum (ASB) since bispectrum can suppress the effect of white noise. Another spectrum called cyclic correntropy spectrum (CCES) is introduced in
  [[46]](https://www.sciencedirect.com/science/article/pii/S1051200422002676#br0460) to improve the recognition performance under non-Gaussian noise, and ResNet is then used for classification. In [[20]](https://www.sciencedirect.com/science/article/pii/S1051200422002676#br0200), I/Q and the discrete orthonormal Stockwell transform (DOST) of I/Q sequences are combined to represent the received signal for CNN-based modulation recognition. Moreover, constellation diagram is another widely used signal representation method for AMR, and the features could be extracted directly from the constellation diagram to determine the modulation scheme. Constellation diagram is converted into 3-channel image in [[54]](https://www.sciencedirect.com/science/article/pii/S1051200422002676#br0540) to leverage the colored [images processing](https://www.sciencedirect.com/topics/engineering/image-processing "Learn more about images processing from ScienceDirect's AI-generated Topic Pages") ability of CNN models, which is further classified by AlexNet and GoogLeNet models. 
  Other representative CNN models, e.g., [ResNet50](https://www.sciencedirect.com/topics/computer-science/resnet50 "Learn more about ResNet50 from ScienceDirect's AI-generated Topic Pages") and Inception ResNet V2 are also applied in [[33]](https://www.sciencedirect.com/science/article/pii/S1051200422002676#br0330), which transfer [constellation points](https://www.sciencedirect.com/topics/engineering/constellation-point "Learn more about constellation points from ScienceDirect's AI-generated Topic Pages") to constellation density matrix (CDM) and mask the CDM with a proper filter to remove information corrupted by high noise. Note that the confusion between 16QAM and 64QAM is very severe, [[71]](https://www.sciencedirect.com/science/article/pii/S1051200422002676#br0710) uses two CNN models to improve the recognition accuracy, and trains two models by using I/Q data and [constellation diagrams](https://www.sciencedirect.com/topics/computer-science/constellation-diagram "Learn more about constellation diagrams from ScienceDirect's AI-generated Topic Pages") respectively.
   The CNN based on constellation diagrams is mainly used to solve the problem of confusion between 16QAM and 64QAM. The cross-entropy loss function is the most commonly used loss function in AMR, perhaps it is not the most suitable loss function for all DL-AMR models. On this basis, the authors propose to use [contrastive loss](https://www.sciencedirect.com/topics/computer-science/contrastive-loss "Learn more about contrastive loss from ScienceDirect's AI-generated Topic Pages") [[27]](https://www.sciencedirect.com/science/article/pii/S1051200422002676#br0270) and compressive loss [[26]](https://www.sciencedirect.com/science/article/pii/S1051200422002676#br0260) as the loss function to enhance the discrepancy of the extracted representations among different modulations, and the corresponding models utilize grid constellation matrix (GCM) and multiple constellation images as input, respectively. To leverage the strong noise resistibility of [cyclic spectra](https://www.sciencedirect.com/topics/engineering/cyclic-spectrum "Learn more about cyclic spectra from ScienceDirect's AI-generated Topic Pages") image and high-order modulation recognition capability brought by constellation diagram, a two-branch CNN is built in [[77]](https://www.sciencedirect.com/science/article/pii/S1051200422002676#br0770) to extract multi-features and then fuse them together. Also based on the idea of [feature fusion](https://www.sciencedirect.com/topics/computer-science/feature-fusion "Learn more about feature fusion from ScienceDirect's AI-generated Topic Pages"), [[93]](https://www.sciencedirect.com/science/article/pii/S1051200422002676#br0930) applied a multimodality fusion model, which fuses different [image features](https://www.sciencedirect.com/topics/computer-science/image-feature "Learn more about image features from ScienceDirect's AI-generated Topic Pages") extracted by CNNs and eight handcrafted features, to obtain more discriminating features. Some other input signal representations, such as eye diagrams [[67]](https://www.sciencedirect.com/science/article/pii/S1051200422002676#br0670), feature point (FP) images [[36]](https://www.sciencedirect.com/science/article/pii/S1051200422002676#br0360), and square feature matrix [[7]](https://www.sciencedirect.com/science/article/pii/S1051200422002676#br0070) are also used as input to the DL-AMR model.


**_3) Efficient CNN architecture design_:** In order to reduce the projected latency in beyond fifth-generation (B5G) communications systems, an improved CNN-based AMR model [[19]](https://www.sciencedirect.com/science/article/pii/S1051200422002676#br0190) is developed by adopting a small number of filters in each layer and reducing the overall number of trainable parameters. The processing time of the model can be less than 0.01 ms to comply with the B5G communications requirement. Despite the reduced number of trainable parameters in this model, it can still maintain a high recognition accuracy. To meet the [baseline requirements](https://www.sciencedirect.com/topics/computer-science/requirement-baseline "Learn more about baseline requirements from ScienceDirect's AI-generated Topic Pages") of 5G services in terms of ultra-reliability and low-latency, a cost-efficient and high-performed CNN is proposed in [[28]](https://www.sciencedirect.com/science/article/pii/S1051200422002676#br0280) to effectively classify the modulations schemes, which adopts various asymmetric kernels in parallel in each convolutional block and skip connections in a block-wise manner throughout the network. Another more lightweight model is proposed in [[60]](https://www.sciencedirect.com/science/article/pii/S1051200422002676#br0600), which introduces the channel [attention mechanism](https://www.sciencedirect.com/topics/computer-science/attention-machine-learning "Learn more about attention mechanism from ScienceDirect's AI-generated Topic Pages") by employing the squeeze-and-excitation (SE) block.

https://github.com/Richardzhangxx/AMR-Benchmark/tree/main/RML201610a
implementation of most of the baseline CNNs


MCNet an efficient CNN network (low cost CNN for robust AMC)
https://ieeexplore.ieee.org/abstract/document/8963964


SISO and MIMO

|Term|Meaning|Expansion|
|---|---|---|
|**SISO**|_Single Input, Single Output_|One transmit antenna → one receive antenna|
|**MIMO**|_Multiple Input, Multiple Output_|Multiple transmit antennas → multiple receive antennas|


Higher-order cumulants

Research on signal modulation identification based on higher-order cumulants was carried out as early as 1992, when the author [[53](https://www.mdpi.com/2079-9292/11/17/2764#B53-electronics-11-02764)] used higher-order cumulants as relevant features and used decision trees to make judgments, resulting in the identification of modulation patterns. Subsequently, many scholars began to use high-order cumulants as features for modulation classification [[54](https://www.mdpi.com/2079-9292/11/17/2764#B54-electronics-11-02764),[55](https://www.mdpi.com/2079-9292/11/17/2764#B55-electronics-11-02764),[56](https://www.mdpi.com/2079-9292/11/17/2764#B56-electronics-11-02764)] and achieved good results. After the development of deep learning, some scholars combined deep learning with high-order cumulants to study a new AMR algorithm.

Y. Wang proposed a CNN-based CO-AMR method [[57](https://www.mdpi.com/2079-9292/11/17/2764#B57-electronics-11-02764)]. The author used CNN to extract the high-order cumulant features of the signal in all antenna datasets and identify sub-results. All sub-results were combined, and finally, using decision rules (direct voting and weighted voting) to complete the classification. Experiments showed that when the signal-to-noise ratio is greater than 0 dB, the recognition accuracy of the algorithm can reach 100%, but at −5 dB, the recognition rate is only 82%. Therefore, it is necessary to further improve the recognition rate under a low signal-to-noise ratio.

From the above literature survey, it can be seen that because CNN is more suitable for extracting information from images, there are not many studies on using CNN to directly extract signal sequence features. Relatively speaking, the ability of RNN to extract features directly from the signal sequence is stronger than that of CNN. Therefore, this paper will introduce the modulation recognition algorithm based on RNN in the next section.


![[Pasted image 20251104052027.png]]




# MAC LAYER SIMULATION
we will need to do this for ble and mac atleast because it will give or generate packet events (timing, size, retries, backoff, source ID, packet type)

- for BLE (advertisers + optional connections) and Zigbee (CSMA/CA behavior).
-  we need it Produce a `.csv` (or `.json`) per capture with `start_time_s`, `end_time_s`, `protocol`, `node_id`, `channel`, `payload_bytes`, `tx_power_dBm`, `retry_count`.

so we can simulate our phy layer exactly like this and we will do such that we get 50ms signal capture (alone rn and then superimpose)


### Mac layer of Zigbee
at an higher level we want **mac layer of zigbee**

|Function|Description|Visible in RF / IQ Domain?|
|---|---|---|
|**Frame generation**|Builds MAC header + payload + CRC.|Indirect — affects frame length / airtime.|
|**CSMA/CA channel access**|Random backoff, clear channel assessment, retries.|✅ Yes — affects _when_ packets appear (timing gaps).|
|**Acknowledgements (ACKs)**|Short ACK frames (11 bytes) sent a fixed time after a data frame.|✅ Yes — short bursts after data frames.|
|**Retransmissions**|Retry after no ACK, up to N times.|✅ Yes — repeating packets separated by backoff.|
|**Beaconing (optional)**|For beacon-enabled networks, coordinator sends periodic beacons.|✅ Yes — regular periodic packets.|
|**Multi-channel operation**|Choose one of 16 channels in 2.4 GHz band.|Indirect — different center frequency.|

for zigbee we must do this 
- **Random packet arrival process**  
    Simulate nodes generating packets as Poisson or periodic sources.  
    → Creates realistic traffic density.
    
- **CSMA/CA behavior**
    - Each node waits a random **backoff** before transmitting.
    - Performs **clear channel assessment (CCA)** — if channel busy, wait again with higher backoff exponent (BE).
    - After channel idle, transmit.  
        → This causes the key visible timing pattern: bursts + idle gaps, sometimes collisions.
- **Transmission duration**  
    Compute using payload length and PHY rate (250 kbps).  
    → This determines how long each burst lasts in IQ.

this will make it even better 
- **ACK frames**  
    After every data frame requiring ACK, schedule an ACK (short burst) after 864 µs (for 2.4 GHz PHY).  
    → CNN may pick up tiny double-burst patterns (data + ACK).
- **Retries / retransmissions**  
    If ACK not received (simulate random 5–10 % loss), retry after backoff.  
    → Adds repeating patterns with variable delays.
- **Backoff exponent (BE) dynamics**  
    Start with BEmin = 3, increase up to BEmax = 5 on failure.  
    → Creates longer delays under contention.
- **Multiple nodes**  
    Have several nodes contending for the channel — collisions lead to overlapping IQ bursts.  
    → This is the heart of realistic coexistence data.
- **Power/range variation**  (no sure if we should do this here we can do this at 3rd stage)
    Give each node slightly different transmit power (e.g. −20 to 0 dBm) and random path loss.  
    → In IQ, this shows up as amplitude variation, which your classifier can learn to handle.


### Mac layer of BLE
BLE’s link layer (often called the Link Layer — LL) handles:

- **Advertising** (broadcasting on three advertising channels 37/38/39)
- **Scanning** (receivers listening for adverts)
- **Connections** (established slaves/masters exchange packets in connection events)
- **Channel selection / hopping** (data channels 0–36 with pseudo-random hopping)
- **Timing & supervision** (connection intervals, slave latency)
- **Ack / retransmit semantics** inside connection events (ARQ at LL)
- **PHY switching** (LE1M, LE2M, LE Coded variants in BLE 5)


These are the essential features that make BLE recognizable in a 50 ms window
1. **Advertising events**
    - Simulate adv events every 20–100 ms per advertiser (configurable).
    - Each adv event typically transmits on up to 3 channels (37,38,39) — model the per-channel timing (three small bursts roughly back-to-back or with tiny gaps).
    - Use small adv payload sizes (6–31 bytes) so advert TX durations are ≪ 1 ms on LE 1M.
2. **PHY rate selection**
    - Use correct symbol rates (1 Mbps or 2 Mbps) to calculate airtime. LE 2M halves the airtime for the same payload.
3. **Randomized adv phase**
    - Each advertiser should pick a random initial offset (phase) so adv events are not perfectly aligned across devices.
4. **TX power variability**
    - Per-node tx power range (e.g., −20 dBm to 0 dBm) to simulate RSSI diversity.


these can make it even better but looks way too hard honestly

- **Multiple advertisers with varied adv intervals**
    - Some nodes advertising at 20 ms, others at 100+ ms — increases capture variability.
- **Scan & scan-responses**
    - Simulate a scanner that occasionally (probabilistically) sends a scan request and triggers a scan response from the advertiser (a short reply after the adv). This creates small reply bursts right after adverts.
- **Connection events (simple model)**
    - Simulate a few connected device pairs with a connection interval (e.g., 7.5–50 ms). Inside a connection event, multiple LL packets can be exchanged back-to-back with short inter-frame spacing.
    - Represent the master/slave alternation as short periodic bursts.
        
- **Occasional collisions**
    - Since BLE has no CCA, overlapping advertisements/data from different devices can collide; let overlaps occur naturally rather than preventing them.
        
- **PHY switching (LE2M or Coded)**
    - Randomly switch some transmissions to LE2M (shorter airtime) or to Coded (longer airtime) if you want BLE-5 variety.
- **Per-packet CFO / timing jitter**
    - Small carrier frequency offset per transmitter (±100–300 Hz) and small time jitter (tens of µs) for realism.


# PHY Layer simulation 
now we got our packets from MAC layer 

### Zigbee
- **Frame construction** — form the MAC/PHY frame: preamble + SFD/sync + PHY header + PSDU (payload) + CRC/whitening.
- **Symbol mapping & DSSS spreading** — map 4-bit symbols → 32-chip pseudo-random sequences.
- **O-QPSK modulation (offset QPSK)** — form I/Q streams by offsetting the Q bits by half a chip period.
- **Chip pulse shaping** — apply the spec pulse (often half-sine / raised-cosine-like per-chip shaping).
- **Upsample / sample-rate conversion** — produce complex baseband samples at your chosen `fs`.
- **Per-packet sender-level impairments** — apply CFO (carrier freq offset), timing jitter, per-packet phase offset, IQ imbalance, and transmitter nonlinearity.
- **Export & metadata** — store waveform and per-packet metadata (start sample, length, tx power, channel, symbol rate, seed).

pulse shaping 
log normal noise 


|Category|Effect|MATLAB Tool / Method|
|---|---|---|
|Pulse shaping|Raised cosine / Gaussian|`comm.RaisedCosineTransmitFilter`|
|IQ imbalance|Gain & phase mismatch|Manual or `comm.IQImbalanceCompensator`|
|DC offset|Constant bias|Add small constant|
|Carrier leakage|LO tone at DC|Add sinusoid or constant|
|CFO|Frequency offset|`comm.PhaseFrequencyOffset`|
|Phase noise|Oscillator jitter|`comm.PhaseNoise`|
|Timing jitter|Sampling time drift|`resample` / variable rate|
|Nonlinearity|PA distortion|`comm.MemorylessNonlinearity`|
|Quantization|DAC limitation|Manual rounding|
|Analog filtering|Band-limiting|`designfilt` / `filter`|


### BLE

|Parameter|Meaning|Example / Default|
|---|---|---|
|Mode|Which PHY mode to use|'LE1M', 'LE2M', 'LE500K', 'LE125K'|
|ChannelIndex|BLE channel 0–39|Randomized 0–36 for data channels|
|SamplesPerSymbol|How many samples per symbol|8 (default, like Zigbee's `SamplesPerChip`)|
|AccessAddress|32-bit address used in BLE packets|Default provided in doc|
|DFPacketType|Direction finding type|'Disabled'|
|WhitenStatus|Data whitening on/off|'On'|
|ModulationIndex|GFSK modulation index|0.5|
|PulseLength|Frequency pulse length|1 symbol interval|

- **Symbol Rate** for each modulation type is correctly handled:
    
    - `LE1M`: 1 Mbps
        
    - `LE2M`: 2 Mbps
        
    - `LE500K`: 500 kbps
        
    - `LE125K`: 125 kbps
        

This part looks **correct**. Just make sure that **samples per symbol** (`samplesPerSymbol`) and **symbol rate** are consistent for each modulation scheme. You've done this by correctly adjusting the `sampleRateBLE` based on `samplesPerSymbol` and `symbolRate`.

f you're going to simulate multiple devices, consider ensuring that the **Access Address** is unique across multiple signals for a more realistic simulation. However, for generating independent signals, this randomness is sufficient




randomise the channel in wlan and zigbee
(ble has channels fortuantely



```matlab
clear; clc; close all;

numSignals = 100; % smaller for testing

outputFolder = "wlan_dataset_simple";

if ~exist(outputFolder, 'dir')

mkdir(outputFolder);

end

wlanTypes = {'VHT', 'HE', 'EHT'};

channelBandwidths = {'CBW40','CBW80','CBW160'};

for n = 1:numSignals

wlanType = randsample(wlanTypes, 1);

switch wlanType{1}

case 'VHT'

cfg = wlanVHTConfig;

cfg.NumTransmitAntennas = 1;

cfg.NumSpaceTimeStreams = 1;

cfg.MCS = randi([0 7]);

cfg.ChannelBandwidth = channelBandwidths{randi([1,3])};

case 'HE'

cfg = wlanHESUConfig;

cfg.NumTransmitAntennas = 1;

cfg.NumSpaceTimeStreams = 1;

cfg.MCS = randi([0 11]);

cfg.ChannelBandwidth = channelBandwidths{randi([1,3])};

case 'EHT'

cfg = wlanEHTTBConfig;

cfg.NumTransmitAntennas = 1;

cfg.NumSpaceTimeStreams = 1;

cfg.NumEHTLTFSymbols = 1;

cfg.MCS = randi([0 11]);

cfg.ChannelBandwidth = channelBandwidths{randi([1,3])};

end

psduLength = 256; % fixed small for simplicity

psdu = randi([0 1], 8*psduLength, 1);

% Generate waveform

txWaveformWLAN = wlanWaveformGenerator(psdu, cfg, 'OversamplingFactor', 1);

% Normalize

txWaveformWLAN = txWaveformWLAN ./ rms(txWaveformWLAN);

% Sample rate

sampleRate = str2double(cfg.ChannelBandwidth(4:end)) * 1e6;

% Save

filename = fullfile(outputFolder, sprintf('wlan_tx_%03d.mat', n));

save(filename, 'txWaveformWLAN', 'sampleRate', 'cfg', 'psduLength');

if mod(n,10) == 0

fprintf('Generated %d / %d WLAN signals\n', n, numSignals);

end

end
```

```
clear; clc; close all;

numSignals = 1000; % Number of synthetic signals to generate

outputFolder = "ble_dataset";

if ~exist(outputFolder, 'dir')

mkdir(outputFolder);

end

%% random phy parameters and geenration

for n=1:numSignals

msgLength = randi([20, 256]);

message = randi([0 1], msgLength, 1);

bleMode = randsample({'LE1M','LE2M','LE500K','LE125K'},1);

bleMode = bleMode{1};

channelIndex = randi([0 36]);

samplesPerSymbol = 8; % fixed

accessAddress = logical(randi([0 1], 32, 1));

mi = 0.45 + 0.1*rand(); % generate in [0.45, 0.55]

modulationIndex = round(mi / 0.005) * 0.005; % round to nearest 0.005

pulseLength = randi([1 4]);

whitenStatus = randsample({'On','Off'},1);

whitenStatus = whitenStatus{1};

DFPacketType = 'Disabled';

txWaveformBLE = bleWaveformGenerator(message, ...

'Mode', bleMode, ...

'ChannelIndex', channelIndex, ...

'SamplesPerSymbol', samplesPerSymbol, ...

'AccessAddress', accessAddress, ...

'DFPacketType', DFPacketType, ...

'WhitenStatus', whitenStatus, ...

'ModulationIndex', modulationIndex, ...

'PulseLength', pulseLength);

txWaveformBLE = txWaveformBLE ./ rms(txWaveformBLE);

switch bleMode

case 'LE1M'

symbolRate = 1e6;

case 'LE2M'

symbolRate = 2e6;

case 'LE500K'

symbolRate = 500e3;

case 'LE125K'

symbolRate = 125e3;

end

sampleRateBLE = samplesPerSymbol * symbolRate;

% ---------- 5. Randomized hardware impairments ----------

gainImb = 0.05 * randn();

phaseImb = (5 + 5*randn()) * pi/180;

dcOffset = (0.002 + 0.002j) .* (0.5 + rand());

freqOff = randi([-500, 500]);

phaseLvl = -85 + 5*randn();

carrierLeakAmp = 0.005 + 0.015*rand();

jitterStd = 5e-9 + 15e-9*rand();

smoothness = 2 + rand()*2;

% IQ imbalance

I = real(txWaveformBLE)*(1+gainImb);

Q = imag(txWaveformBLE)*(1-gainImb);

Q = Q * exp(1j*phaseImb);

txWaveformBLE = I + 1j*Q;

% DC offset

txWaveformBLE = txWaveformBLE + dcOffset;

% CFO

cfo = comm.PhaseFrequencyOffset('FrequencyOffset', freqOff, 'SampleRate', sampleRateBLE);

txWaveformBLE = cfo(txWaveformBLE);

% Phase noise

phNoise = comm.PhaseNoise('Level', phaseLvl, 'FrequencyOffset', 1e3);

txWaveformBLE = phNoise(txWaveformBLE);

% PA nonlinearity

pa = comm.MemorylessNonlinearity('Method', 'Modified Rapp model', 'Smoothness', smoothness);

txWaveformBLE = pa(txWaveformBLE);

% Carrier leakage

t = (0:length(txWaveformBLE)-1).' / sampleRateBLE;

carrierLeakTone = carrierLeakAmp * exp(1j*2*pi*0*t);

txWaveformBLE = txWaveformBLE + carrierLeakTone;

% Timing jitter

jitter = randn(size(t)) * jitterStd;

tJittered = t + jitter;

txWaveformBLE = interp1(t, txWaveformBLE, tJittered, 'linear', 'extrap');

% Band-limiting

% Choose passband between 0.2*Fs and 0.45*Fs

Fp = (0.2 + 0.25*rand()) * sampleRateBLE;

Fs_stop = 0.5 * sampleRateBLE; % stopband < Nyquist

% Design lowpass FIR

d = designfilt('lowpassfir', ...

'PassbandFrequency', Fp, ...

'StopbandFrequency', Fs_stop, ...

'SampleRate', sampleRateBLE);

% ---------- 6. Wireless channel effects ----------

% FSPL

fc = 2.45e9;

lambda = physconst('LightSpeed')/fc;

distance = 10 + 40*rand(); % 10-50 m

L_dB = fspl(distance, lambda);

txWaveformBLE = txWaveformBLE * 10^(-L_dB/20);

% Rayleigh fading

rayChan = comm.RayleighChannel( ...

SampleRate = sampleRateBLE, ...

PathDelays = [0 1e-7 3e-7], ...

AveragePathGains = [0 -3 -6] + randn(1,3), ...

MaximumDopplerShift = 1 + 9*rand(), ...

NormalizePathGains = true);

txWaveformBLE = rayChan(txWaveformBLE);

% AWGN

SNR_dB = 15 + 10*rand();

awgnChan = comm.AWGNChannel('NoiseMethod','Signal to noise ratio (SNR)','SNR',SNR_dB);

txWaveformBLE = awgnChan(txWaveformBLE);

% ---------- 7. Save waveform ----------

filename = fullfile(outputFolder, sprintf('ble_tx_%04d.mat', n));

save(filename, 'txWaveformBLE', 'sampleRateBLE', ...

'gainImb', 'phaseImb', 'dcOffset', 'freqOff', ...

'phaseLvl', 'carrierLeakAmp', 'jitterStd', 'smoothness', ...

'distance', 'L_dB', 'SNR_dB', ...

'bleMode', 'channelIndex', 'samplesPerSymbol', ...

'modulationIndex', 'pulseLength', 'whitenStatus', 'DFPacketType', ...

'msgLength');

if mod(n, 50) == 0

fprintf('Generated %d / %d BLE signals...\n', n, numSignals);

end

end

disp('✅ BLE Dataset Generation Comp
```


%% Zigbee (IEEE 802.15.4) PHY Transmitter Dataset Generator

clear; clc; close all;

numSignals = 1000; % Number of synthetic signals to generate

outputFolder = "zigbee_dataset";

if ~exist(outputFolder, 'dir')

mkdir(outputFolder);

end

%% Zigbee PHY Configuration

cfgZigbee = lrwpanOQPSKConfig( ...

Band = 2450, ... % MHz — 2.4 GHz ISM band

SamplesPerChip = 8, ... % Time resolution

PSDULength = 80); % PHY Service Data Unit (bytes)

disp(cfgZigbee);

sampleRate = cfgZigbee.SampleRate;

%% Dataset Generation Loop

for n = 1:numSignals

% ---------- 1. Random payload ----------

psduLength = randi([30, 127]);

psdu = randi([0 1], psduLength*8, 1);

txWaveform = lrwpanWaveformGenerator(psdu, cfgZigbee);

txWaveform = txWaveform ./ rms(txWaveform); % Normalize power

% ---------- 2. Randomized hardware impairments ----------

gainImb = 0.05 * randn();

phaseImb = (5 + 5*randn()) * pi/180;

dcOffset = (0.002 + 0.002j) .* (0.5 + rand());

freqOff = randi([-500, 500]);

phaseLvl = -85 + 5*randn();

carrierLeakAmp = 0.005 + 0.015*rand();

jitterStd = 5e-9 + 15e-9*rand();

smoothness = 2 + rand()*2;

% ---------- 3. Apply hardware impairments ----------

I = real(txWaveform)*(1+gainImb);

Q = imag(txWaveform)*(1-gainImb);

Q = Q * exp(1j*phaseImb);

txWaveform = I + 1j*Q;

txWaveform = txWaveform + dcOffset;

cfo = comm.PhaseFrequencyOffset('FrequencyOffset', freqOff, 'SampleRate', sampleRate);

txWaveform = cfo(txWaveform);

phNoise = comm.PhaseNoise('Level', phaseLvl, 'FrequencyOffset', 1e3);

txWaveform = phNoise(txWaveform);

pa = comm.MemorylessNonlinearity('Method', 'Modified Rapp model', 'Smoothness', smoothness);

txWaveform = pa(txWaveform);

t = (0:length(txWaveform)-1).' / sampleRate;

carrierLeakTone = carrierLeakAmp * exp(1j*2*pi*0*t);

txWaveform = txWaveform + carrierLeakTone;

jitter = randn(size(t)) * jitterStd;

tJittered = t + jitter;

txWaveform = interp1(t, txWaveform, tJittered, 'linear', 'extrap');

d = designfilt('lowpassfir', ...

'PassbandFrequency', 1.5e6 + 0.2e6*rand(), ...

'StopbandFrequency', 2e6, ...

'SampleRate', sampleRate);

txWaveform = filter(d, txWaveform);

% ---------- 4. Apply wireless channel effects ----------

% Randomize channel parameters for realism

fc = 2.45e9;

lambda = physconst('LightSpeed')/fc;

distance = 10 + 90*rand(); % 10-100 m

L_dB = fspl(distance, lambda);

txWaveform = txWaveform * 10^(-L_dB/20);

% Rayleigh fading (randomize path gains slightly)

rayChan = comm.RayleighChannel( ...

SampleRate = sampleRate, ...

PathDelays = [0 1e-7 3e-7], ...

AveragePathGains = [0 -3 -6] + randn(1,3), ...

MaximumDopplerShift = 1 + 9*rand(), ... % 1-10 Hz Doppler

NormalizePathGains = true);

txWaveform = rayChan(txWaveform);

% AWGN (random SNR 15-25 dB)

SNR_dB = 15 + 10*rand();

awgnChan = comm.AWGNChannel('NoiseMethod','Signal to noise ratio (SNR)','SNR',SNR_dB);

txWaveform = awgnChan(txWaveform);

% ---------- 5. Save waveform ----------

filename = fullfile(outputFolder, sprintf('zigbee_tx_%04d.mat', n));

save(filename, 'txWaveform', 'sampleRate', ...

'gainImb', 'phaseImb', 'dcOffset', 'freqOff', ...

'phaseLvl', 'carrierLeakAmp', 'jitterStd', 'smoothness', ...

'distance', 'L_dB', 'SNR_dB'); % Save channel parameters too

if mod(n, 50) == 0

fprintf('Generated %d / %d signals...\n', n, numSignals);

end

end

disp('✅ Zigbee Dataset Generation Complete');