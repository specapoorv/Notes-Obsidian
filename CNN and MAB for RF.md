Spectrum Management 

IQ signal :
actuall transmitted signal is an electromagnetic wave with 
$$E(t)=A(t)cos(2πfc​t+ϕ(t))
$$
the antenna converts the E field into Voltage but we cant digitize it we will need a multi gHz ADC
so we downconvert it by quadrature downconversion 
by multiplying the signal with 2 local oscilattor waves
$$r(t)cos(2πfc​t )(in-phase mixer)
$$
$$r(t)sin(2πfc​t) (quadrature mixer)​​$$
so we get (after low pass filtering)
I(t) and Q(T) from each
then we combine it into a complex signal I(t) + jQ(t) which is the IQ signal
now the ADC individually samples it and each I,Q pair is stored in bits

now to classify different signals we need different IQ sample of different sources
- **Bluetooth (FHSS @ 2.4 GHz)**
- **ZigBee (DSSS @ 2.4 GHz)**
- **Wi-Fi (OFDM @ 2.4/5 GHz)**
- **Microwave oven leakage (broadband noise around 2.45 GHz)**

there are public datasets available in _RadioML_ site so we can train various prototypes directly or we can capture our own dataset with _SDR_ and label manually or we can also simulate manually using _scapy_
ideally we should create our dataset from all the sources but a more comprehensive look at the data is needed

now what CNN will do is learn spatio temporal patterns in IQ (or derived spectrogram) samples

now the community has made some cnns but no standard cnn yet
**O’Shea et al., “Convolutional Radio Modulation Recognition Networks” (2016)**
- Input: raw I/Q (2 × N matrix)
- Layers
    1. Conv1D (64 filters, kernel ~8–16)
    2. Conv1D (64 filters)
    3. Dense (128)
    4. Softmax output (modulation class)
- Activation: ReLU, dropout regularization

this was the first CNN isnt that heavy or fancy but it outperformed KNN or SVM methods

**O’Shea & West, “Over-the-Air Deep Learning Based Radio Signal Classification” (2017)**
they added residual in this taking inspiration from resnet 
(in ResNet some skip connections that bypasses the layer was fromed to mitigate vanishing gradient problem
Think of each block as learning only the **delta (residual)** needed to refine the previous layer’s representation  not to relearn everything
So deeper layers become like fine-tuners instead of complete transformers of dat)

now we finally got spectograms based CNNS
they geenrally used time frequency images like STFT or CWT

VGG style networks are also released 
VGG are basically network with depth and and small filtes and uniform blocks 

now **“CNN-LSTM for Automatic Modulation Classification” (Yang et al. 2020)**
CNN + LSTM is used as hybrid model these are very good and we should explore them because in the previous methods High SNR is usually there but in these hybrids it works with Low SNR as well 
Hybrid models are robust for bursty signals like Bluetooth hopping or ZigBee packets
but they wont be lightweight i feel

other lightweight alternatives ould be to use backbone as mobilenet or efficeint net and use with maybe raw data or spectograms 
we need to train and see how it works

some advanced method includes Complex valued CNN
because till now we are feeding I and Q in seperate image channels
but in these they use somthing called complex convolutions and complex activations 
can look into these but i am not sure

Transformer - CNN hybrids are also there but again their weight will be a big problem and the amount of data i am not sure we can provide with enough diversity


now these all we were essentially not taking the CNNs embedding but just the results what CNNs think, but our main decision maker is MAB and not CNN 
so we can feed CNN's embedding into MAB instead for better result but it will reduce interpretability of our pipeline

Self-Supervised Feature Learning for Wireless Signals
there are some papers related to this as well

so either we can just use as a classifier or use their embedding as feature for MAB 
it is essentailly a simple contextual bandits problem, thompson sampling is very much used here in research 

https://www.sciencedirect.com/science/article/pii/S0140366422002614
i gave this paper a comprehensive read 
their objective is to improve the spatial reuse of radio channels of WLANs by modifying the configuration of the TX_PWR(transmit power) and OBSS/PD(essentially the clear-channel sensitivity i am not really sure) parameters of each AP. using MAB

their reward function is made such to penalise both unfairness and low efficiency 
$$R=N1​i∑​max(Ti​)Ti​​−λ⋅var(Ti​)$$
Ti is throughtput per STA

- djacent configurations (e.g., TX_PWR = 18 dBm vs. 17 dBm) often have **similar rewards** (smoothness assumption).
- So rather than explore totally random settings, they sample nearby to previously good ones.  
    → Faster convergence, less disruption to users.

so we can essentially build on this paper by creating it a contextual MAB problem and adding thomson sampling 

nalytical channel allocation can’t handle the high-dimensional, dynamic nature of dense WLANs. thats why MAB is needed

so here the reward function is pretty unique

|Priority|Objective|Description|
|---|---|---|
|(i)|Minimize starving STAs|Any STA with throughput below 10% of its ideal throughput (attainable throughput) is considered _starving_.|
|(ii)|Maximize fairness|Make throughputs of STAs as balanced as possible.|
|(iii)|Maximize aggregate throughput|Increase total throughput of the network.|

now because each arm means a unique configuration and there are huge amt of configuration what they did was they mainatained a reservoir, i.e a managable subset of configuration so again the same thing as in Thompson sampling and gaussian based sampling instead of uniform random sampling they did this to kind of dilute the infinite configgurations
which is done by the sampler

![[Pasted image 20251027175205.png]]

Optimizer is the MAB agent 
![[Pasted image 20251027175403.png]]
just a pseudo code fairly basic MAB just the notations lil different here

they used the term regret bound its just a kind of metric
it measures how much total reward we lost compare to an oracle 
regret bound tell us how fast the algorithm learns and gives the best configuration

Different bandit algorithms have different theoretical regret growth rates
like epsilon greedy or linUCB or thompson sampling and each has  a different regret order 

so we can afford to experiment for long time so with should have low regret

**but this only matters if our agent learns online** 
and we need online learning here because in general bandits are onlin learners and in our case the environment is non stationary 
although we can train something like a policy network as well but since they ask for MAB we gotta do it like this

they also used a sampler - proposes _new candidate configurations_ to expand the optimizer’s search space efficiently
so they build this proabilistic model using gaussian gamma something for sampling but still allow exploration
 
### CUSUM & EWMA = Online Anomaly detection
detects gradual changes by accumulating deviations from a target mean
so we computue cumulative sum of deviations of each data point from the expected mean
when this cumulative deviation crosses a threshold it signals that process mean has shifted

EWMA smooths data over time by giving more weight to recent observations 

now in our case 
online CUSUM/EWMA on airtime/CCA busy/Noise Floor to flag meaningful shifts in seconds, not minutes.

we are collecting rapidly sampled metrics of airtime utilisation, CCA Busy is fraction of time the PHY senses energy above threshold, Noise floor (background noisy)

so we want to detect small but meaningful changes in these
for example we somehow measure the airtime utilisation like this 

|t|Measured Airtime (%)|
|:-:|:-:|
|1|50.2|
|2|49.5|
|3|50.8|
|4|49.9|
|5|50.1|
|6|56.0|
|7|59.8|
|8|61.2|
|9|59.9|
|10|60.3|
now if we do EWMA on this 

|t|xₜ|zₜ|Δ = zₜ−μ₀|
|:-:|:-:|:-:|:-:|
|1|50.2|0.3×50.2 + 0.7×50 = **50.06**|+0.06|
|2|49.5|0.3×49.5 + 0.7×50.06 = **49.89**|−0.11|
|3|50.8|0.3×50.8 + 0.7×49.89 = **50.16**|+0.16|
|4|49.9|0.3×49.9 + 0.7×50.16 = **50.08**|+0.08|
|5|50.1|0.3×50.1 + 0.7×50.08 = **50.09**|+0.09|
|6|56.0|0.3×56.0 + 0.7×50.09 = **51.89**|+1.89|
|7|59.8|0.3×59.8 + 0.7×51.89 = **54.26**|+4.26|
|8|61.2|0.3×61.2 + 0.7×54.26 = **56.29**|+6.29|
|9|59.9|0.3×59.9 + 0.7×56.29 = **57.37**|+7.37|
|10|60.3|0.3×60.3 + 0.7×57.37 = **58.26**|+8.26|
so we can raise an alert at t=7 itself depending on our threshold

not sure of this but we can measure airtime etc using per-interval counters in linux `/sys/kernel/debug/ieee80211/phy*/ath9k/chanstats` or `iw dev wlan0 survey dump` something like this is there probably

or we can use an SDR

 Radio 2 (Sensing)
     │
     ├─► Airtime(t) ─► EWMA ─► CUSUM ─► Event flag
     ├─► CCA_busy(t) ─► EWMA ─► CUSUM ─► Event flag
     └─► Noise_floor(t) ─► EWMA ─► CUSUM ─► Event flag
                                 │
                                 └──► RL Agent


so we can use these flags in RL agent itself or better as into some low level controller this architectural decision need to be done

### Zero impact serving
Zero-impact serving: ensure sensing never drains client airtime beyond an SLA (e.g., <2%).

we need our sensing radio to steal very low airtime 
The AP is allowed to spend up to **2% of total airtime** on sensing activities,  
so that clients lose **no more than 2%** of their possible airtime capacity.

for additional radio this seems easier to achieve
With an additional dedicated radio, **“zero-impact serving”** means that your **client-serving radio never gives up airtime**, while the **scanning radio continuously senses the RF environment** maintaining both SLA guarantees and real-time awareness.



# Part 3
## Bayesian Optimiser
input :  Configuration parameters (channel width, TX power, OBSS-PD threshold, etc.)
output : Observed outcomes (throughput, retries, latency, etc.)

BO assumes there’s an _unknown function_ f(x) mapping configuration vector x → performance (reward of MAB):
so we place this prior over f like a gaussian process and after some observation update posterior which gives mean performance and Uncertainty

so BO is a meta learner, it shapes MAB's reward model or more precisely its priors

|Layer|Role|
|:--|:--|
|**MAB layer (online)**|Picks which configuration “arm” to try at each interval. Observes reward → updates stats.|
|**BO layer (meta-model)**|Learns a _surrogate function_ of reward vs configuration. Predicts expected performance of untried arms. Feeds priors or bias into MAB.|

so now instead of starting all arms as equal, bandit already knows ok which regions of config space looks promising

essentially BO controls which arms to give so in the paper above there was a sampler this is very similar to that 
![[Pasted image 20251027175205.png]]
