**TL;DR given at the end**

#### CV Module
- I decided to go with YOLO for the first iteration. The dataset was already provided, so I augmented it and trained a model. Accuracy on the test set was pretty good, which was expected since the train and test distributions were very similar. This confirmed that the CV part can be handled reliably with object detection models. Also, since there was no mention of overlapping entities in the problem statement, YOLO felt like a solid choice. alternate cv models like DeTR etc would have made the system more robust but given the amount of original dataset and time constraint i put it on low priority

- HSV-based CV segmentation works for obvious colors (e.g., Pikachu yellow), but fails with camouflage.
	![[Pasted image 20250923205335.png]] and add k cluster point also 
- SAM or other segmentation methods are heavier, it took around 30 seconds for 1 centroid to segment and that too might only segment parts, not full body.
![[Pasted image 20250923205228.png]]
i thought of checking center color (like yellow for pikachu) if yes then do hsv masking and centroid by contour 
but if not then using some segmentation models


for finding centroids inside bounding boxes i
- Started with manual HSV ranges for Pikachu, Bulbasaur, Mewtwo, and Charizard.
- Observed that while they work in controlled cases, they fail when colors shift or the background overlaps in hue

the centroid detection was **too brittle** to color variation.
k mean clustering method was much more reliable thats why i sticked with it 
Used the **center patch hue** to choose which cluster corresponds to the Pokémon body.


To make our Pokémon detection model more **robust to sprite variations and backgrounds**, we designed and iteratively improved a **dataset generator script**. The goal was to create realistic training images

used variety of different sprites of pokemons including fan art too, added augmentation
occlusions by adding objects 
![[Pasted image 20250923205309.png]]
changed hsv values to simulate camoflauging and lighting conditions 
random different backgrounds sizes 
very less overlapping of poekmons because our test dataset is like that
added empty background scenes so model doesnt hallucinate 

then trained model2 with synthetic dataset 1 + original dataset 
and tested on normal, hard cases, also did stress test for tesing robustness
![[Pasted image 20250923204505.png]]
(no image detected as expected for stress test)

overall results were good 
in hardcases there were some problems with same pokemon getting multiple bounding boxes which was expected

faced some problem with curriculum learning that is finetuning on original then fintunign the trained on on synthetic 1, model was either catastrophe learning or not learning new dataset,

after running on test dataset 
my YOLO-based object detection model struggled with two major issues:
1. **Large objects** – The model consistently failed to detect very large Pokémon because it had never seen objects of that scale during training.
2. **Small, translucent objects** – Tiny dots with low visibility were often misclassified as charizard
![[Pasted image 20250923204316.png]]
![[Pasted image 20250923204354.png]]



so for this i created another synthetic dataset (dataset 4) and that fixed most of it
but some sprites were not being detected possibly because in my dataset i always used low resolution sprites and no high wuality 3d type of avatar

so i created another dataset with this specificity 
and this time i merged dataset 3 + original + dataset 5 to get 2000 images
now we had enough image to upgrade models capacity so that it can potentially captuure identity instead of visuals
so i trained yolov8 m now for 25 epochs this time results were satisfactory
![[Pasted image 20250923204830.png]]
![[Pasted image 20250923204957.png]]
(dataset5-combined : train_batch)

### NLP Module
- For the NLP module, I don’t have much prior experience, so I started simple with zero-shot classification using BART-NLI and RoBERTa-NLI. Since I didn’t have a good sense of the test data, it was hard to estimate if these models would work perfectly. I also considered a rule-based system as a helper and came across entity-specific embeddings, which could be used to do “target-related sentiment analysis,” which is basically what we want
`insert some bart example etc`
or we can say its a stance detection problem, also after testing with like 50 words paragraph, due to military nature of orders, bart natural language pretrained model fails 
tried finetuning bart but it required lot of data which was hard to procure

used premise hypothesis in BART zero shot, tried with different premises and hypothesis but the overall result was bad so skipped it(Hypotheses like _“Mewtwo must be attacked”_, _“Mewtwo must be defended”_, _“Mewtwo is not mentioned”_.)

tried with gemini api for *style transfer* to convert mission orders to Natural language so model could understand better but results were counter intiuitive, also using gemini sounded bad so skipped this method

experimented with T5 zeroshot that also wasnt reliabl enough, tried it for ambiguity detection that is if only 1 pokemon is explciitely and clearly ordered to be neutralised return that pokemon else return ambiguous 

roBERTa -Large-MNLI felt much better on long formal paragraphs, same hypothesis testing with it, produce cleaner and more consistent results than T5 but still unreliable
but roBERTa cant take more than 512 tokens, BART can take 1024 tokens 

so to solve this problem of long orders i first considered doing chunking, sliding window chunking with overlaps, aggregation etc but my lack of expertise in NLP led to not do this methods for now 

then i thought of finetuning BART but the lack of data and BART's capacity being very high its obvious it wont converge 
`maybe insert capacity image from goodfellow`
Initial attempts using **BART** gave **low accuracy**, likely due to:
- Small dataset (~500 labeled examples, even with augmentation to ~1000).
- BART being a **generation-focused seq2seq model**, not ideal for classification.
- Overfitting risk when fine-tuning large models on small datasets.

hence i shifted to something lightweight so i chose distillbert
but if we are going for lightweight then we obviously cant pass whole 1000 words orders
full finetuning was not an option for any model because of low dataset, so i used LoRA

after careful analysis of test dataset i realised the reports were **noisy, repetitive, and contained multiple synonyms** for the same entities (e.g., “sprout toad,” “green seedling,” “plant reptile” → Bulbasaur).
so 
i thought of a  simple solution of only applying distillbert on sentences and then aggregating for paragraph features

generated some dataset using these prompts 
- `add here`
then augmented it using nlpaug library

now i came accrosss this issue 
- Some sentences contained **confirmed instructions** → highly predictive.
- Some were **scout reports** → informative but not decisive.
- Others were miscellaneous procedural info → irrelevant to target decision.

and in this model we are not doing any type of - - Temporal relationships or last sentence overriding etc (this is still didnt fixed because test dataset itself didnt need any)

i first tried training a small classifier for this,
first i got sentence embeddings usin `name` and then a mlp classification head
 - Confirmatory → High weight 
    - Scout/Informative → Medium weight
    - Misc/Procedural → Low weight

but the model was struggling to distinguish between confirmatory and info , and due to these 3 label classfication miscs probability was also diluting

so i retrained it now on binary classification that is misc vs info

when i first trained distillbert i did it in 100 200 word paragraphs and 6 label classfication 4 pokemons 1 none 1 ambiguous
but now putting distillbert on sentence level classification it hallucinated 
so i tried to create multi task classifier 
- **Pokémon head** → classifies which Pokémon is mentioned (or None).
- **Intent head** → classifies intent (positive, negative, neutral).

i also tried getting embeddings and for inter sentence relation doing embedding similarity etc 
thought of doing an attention based aggregation on these embeddings, but again to train such transformer we would require long paragraphs data 

and training this multi head classifier with even 1000 examples was prone to errors and poor generalisation and so training this was pain so i tried another solution 

creating labels like pokemon: not hostile, pokemon: hostile 
but this created 9 labels and with less data model was not able to fine the subtle difference between a pokemon: hostile and pokemon: not hostile sentences


but i observed by looking at the embeddings and visualising using MAP that model was doing good in seperating pokemons its just hostility was the problem
![[Pasted image 20250923205851.png]]

so i decided to train a model that just detects pokemon name for that sentence, like if that sentence talks about that pokemon or not 
initially i took the already finetuned distillbert on 9 labels embeddings pass it to mlp classifier, but it was getting complicated and the dataset was not made for this purpose

so i created another dataset used distillbert and lora for this, trained again, basically entity prediction
this worked pretty well

next step was finding the intent of that statement towards that pokemon, training this model was hard because military statements are usually neutral and semantic meaning between hostile and non hostile arent that distinguishable

first fumbling i did was in prompting `add prompt here`
i was using old hostile non hostile dataset that represented intent of pokemon in that sentence but we want to see the intent of order towards the pokemon
not a big problem but important statements like, neutralise mewtwo werent detected 


i also tried another approach using distillbert_entity_hostile model to feed in the confidence value to BART by tags but it didnt work
- raw DistilBERT outputs included tags like `[Pokémon: Pikachu | Confidence: 0.6714] …` which could not be directly used by BART zero-shot models.
- Feeding raw tags into BART caused incorrect outputs (e.g., BART “not targeting” any Pokémon) because it didn’t understand what the tags meant.

i then tried doing something like this with tags
"{Pokémon name} was {qualifier} spotted in the following context: {original sentence}."
or 
The statement talks about Pikachu: Scouts described sightings of tiny thunder beast moving in small clusters, often accompanied by subt...


but that also didnt work


i tried a very naive approach just to find some insights
Naive aggregation : Summing per-statement confidence scores for each Pokémon to select the most mentioned

this didnt work that means most of the paragraph talks about lot of pokemons and not only the pokemon that is the target


i tried BART again to classify each statement as:

- Target-positive (Pokémon is the target)
- Target-negative (Pokémon is not a target)
- Neutral (mention without target implication)
for each statement and getting positive vs negative scores
BART fumbling made me leave bart completely now 

- Hostility labels were not capturing your real need — you wanted to know **whether a sentence is “target-relevant” or not**, not whether it is hostile.
- Sentences mentioning Pokémon but with “Not Hostile” labels were still being classified as actionable, confusing the model.

so i generated another dataset that only tells if it is target related (0) or not (1)
this time distillbert model with this dataset worked not as accurate but enough for me to progress

then later i trained another basic model that just tells if the given sentence is info related or confirmatory 
same pipeline = sentence embedding then SVM 
![[Pasted image 20250923205458.png]]
this solves the problem of subtle distinction between Info and Confirmatory sentences.




- **Breaking down the problem into modular tasks** made it easier to handle subtle distinctions without heavy transformer fine-tuning.
at the end 
We had four models:
1. **DistilBERT – Pokémon detection**
    - Input: sentence
    - Output: Pokémon entity present or not
    - Task: Named entity recognition / classification
2. **DistilBERT – Positive/Negative**
    - Input: sentence
    - Output: Positive (disruptive/target-relevant) or Negative (harmless)
    - Task: Threat-level classification
    - Problem: Weak performance on ambiguous sentences
3. **Embedding + MLP – Info vs Confirmatory vs Misc**
    - Input: sentence embeddings
    - Output: Info, Confirmatory, or Misc
    - Task: Filtering out irrelevant (Misc) sentences
4. **Embedding + SVM – Info vs Confirmatory**
    - Input: sentence embedding
    - Output: Info vs Confirmatory
    - Task: Fine-grained distinction for confidence weighting

(also to make these 4 models more robust i applied temprature scaling for more realistic confidence scores, because distillbert models were pretty overconfident almost always)

![[Pasted image 20250923214156.png]]
these blue graphs are = mean prob + neg prob

now that we had out sentence level features sorted 
i needed some way to get paragraph features
and positive/negative classifier was sometime unreliable 
so i needed some way to use probabilistic scores

initially i thought of simple probabilistic finite state machine
that works sequentially so it will help in temporal understanding
- **Sequential processing:**
    - Each sentence updates Pokémon-specific states.
    - Probabilities accumulate over sentences.
    - Independent assumption: inter-statement correlations are ignored.

but i couldnt try it because of time constraint and 

second was bayesian network this also solves temporal issues
- **Idea:** Maintain a **probability distribution (belief)** over candidate Pokémon as you read each sentence sequentially.
but again i didnt do it because how quickly this network can go exponentially big
With multiple models per statement and multiple statements per paragraph, the conditional probability tables (CPTs) would explode combinatorially.

next simple solution i thought of was
With multiple models per statement and multiple statements per paragraph, the conditional probability tables (CPTs) would explode combinatorially.

i trained a simple random forest by giving it some extra features in hopes of getting good results but again at the end i will need long pargraphs for features which are hard to get 

and my simple aggregation score rule actually was working decent enough

first i analysed

- Demonstrated that **the aggregation was dominated by multiple weaker positives**, not by strong negatives.
so i only took sentences that had pokemon probability > 0.2


- **Sentence-level predictions were noisy:**
    
    - Each sentence had a distribution over Pokémon, Positive/Negative probabilities, Info/Confirmatory probabilities, and Important/Misc probabilities.
        
    - For example, a sentence could mention “Charizard” with 0.96 probability, but also small probabilities for other Pokémon.
        
- **Simple aggregation led to wrong predictions:**
    
    - Initially, we were taking **maximum absolute score** across Pokémon.
        
    - This caused Pokémon that appeared rarely but had high probability in a single sentence (like Bulbasaur) to dominate, even though the context clearly pointed to Charizard.

- **Not normalizing by occurrence:**
    
    - Some Pokémon appeared in many sentences with moderate probability, but the system would favor a Pokémon appearing only once with extremely high probability. 
- **Low-probability noise:**
    
    - Sentences sometimes assigned small probabilities to irrelevant Pokémon. Including them in aggregation caused skewed scores.

after tesing various features for aggregation, designed a handcrafted aggregation rule

(mean_prob + mean_neg) * math.log(n_sent + 1)

- Both `mean_prob` and `mean_neg_prob` contribute positively.
- Sentence count should scale the final score to account for more evidence.

![[Pasted image 20250923210713.png]]

![[Pasted image 20250923210934.png]]

![[Pasted image 20250923211023.png]]
this graph was the reason for p_thresh > 0.2 
![[Pasted image 20250923211335.png]]


### RL = Decision Model
- The scoring is fully based on the reward function, so it felt natural that a reinforcement learning agent could be useful for decision-making (like deciding whom to attack, when to skip, ammo management, etc.). a heatmap or grid representation handle overlapping targets, enabling the agent to learn spatial relationships. While RL could theoretically be applied using DQN or policy-gradient methods, the static and fully observable nature of the environment means that RL would be unnecessarily complex for this task


![[Pasted image 20250923214816.png]]

- created these features 

    now i considered it contextual bandit problem, initially thought of PPO etc but without good labeled dataset theres no point,
	so these features were State, and action either to hit or to skip and we use similar reward function as with problem statement
	so i used Neural network based contextual bandit with UCB 
	and basically for first batch of data that i generated and augemnted it wasnt good, but model would have converged if more dataset was given, looking at the remaining time i left this approach



### Tl;dr
(chatgpted)
Here’s a clean, structured **pipeline flow summary** based on your report, capturing the end-to-end system you designed for the hackathon:

---

## **Pipeline Overview**

The project consisted of three main modules: **Computer Vision (CV)**, **Natural Language Processing (NLP)**, and **Decision / Reinforcement Learning (RL)**. Each module was developed iteratively, with robustness and modularity in mind.

---

### **1. CV Module – Pokémon Detection and Centroid Extraction**

**Objective:** Detect Pokémon in images and determine the centroid of each detected Pokémon.

**Steps & Insights:**

1. **Model Choice:**
    
    - YOLO (You Only Look Once) chosen for object detection.
        
    - Trained on provided dataset with augmentation.
        
    - Alternate CV models (e.g., DeTR) considered but deprioritized due to time constraints.
        
2. **Color-based Segmentation:**
    
    - HSV-based segmentation worked for obvious colors (e.g., Pikachu yellow).
        
    - Failed under camouflage, lighting variation, or background overlap.
        
3. **Centroid Detection:**
    
    - Manual HSV ranges were too brittle.
        
    - Switched to **K-means clustering** inside bounding boxes.
        
    - Cluster corresponding to Pokémon body determined using **center patch hue**.
        
4. **Dataset Augmentation:**
    
    - Added variety: multiple sprites, fan art, occlusions, random backgrounds, altered HSV values.
        
    - Created multiple synthetic datasets to handle edge cases:
        
        - **Large objects** – previously unseen scales.
            
        - **Small / translucent objects** – tiny dots with low visibility.
            
        - **High-resolution 3D avatars** – improved model capacity.
            
5. **Training Strategy:**
    
    - Combined original + synthetic datasets.
        
    - Trained YOLOv8 for 25 epochs.
        
    - Stress-tested model; results satisfactory with some minor issues (e.g., multiple bounding boxes for same Pokémon).
        

**Outcome:** Robust Pokémon detection across various scales, backgrounds, and sprite variations.

---

### **2. NLP Module – Paragraph & Sentence Analysis**

**Objective:** Analyze orders/reports to identify Pokémon-related actions and intents.

**Challenges:**

- Long paragraphs (over 512 tokens).
    
- Noisy, repetitive language with multiple synonyms for the same Pokémon.
    
- Ambiguity in military instructions.
    
- Limited labeled dataset (~500–1000 examples).
    

**Approach & Steps:**

1. **Zero-shot / Pretrained Models:**
    
    - Initial experiments: BART-NLI, RoBERTa-NLI, T5 zero-shot.
        
    - Problems: low accuracy, failed with military language, and paragraph length constraints.
        
2. **DistilBERT + LoRA (Lightweight Finetuning):**
    
    - Sentence-level classification instead of full paragraph.
        
    - Modular multi-task pipeline:
        
        - **Pokémon detection:** Sentence contains Pokémon or not.
            
        - **Intent detection:** Positive/Negative (target-relevant or harmless).
            
        - **Info vs Confirmatory vs Misc:** Filter irrelevant sentences.
            
        - **Info vs Confirmatory:** Fine-grained confidence scoring.
            
    - Temperature scaling applied to reduce overconfidence.
        
3. **Aggregation to Paragraph-level Features:**
    
    - Simple rule-based aggregation using sentence-level probabilistic scores:
        
        ```
        aggregation_score = (mean_prob + mean_neg_prob) * log(n_sent + 1)
        ```
        
    - Handled low-probability noise and uneven sentence contributions.
        
    - Thresholded sentences with Pokémon probability > 0.2 to avoid skewing by weak positives.
        
4. **Insights from Modular Approach:**
    
    - Breaking down tasks reduced need for heavy transformer fine-tuning.
        
    - Sentence-level models allowed focused learning despite small dataset.
        
    - Aggregation rules captured paragraph-level context without requiring full sequential modeling.
        

**Outcome:** Reliable sentence-level predictions, aggregated to extract paragraph-level actionable insights.

---

### **3. RL / Decision Module – Contextual Bandit**

**Objective:** Use extracted CV + NLP features to make decisions about which Pokémon to attack, skip, or ignore.

**Steps & Insights:**

1. **Feature Design:**
    
    - State: CV + NLP extracted features (detected Pokémon, intent, confidence scores, etc.)
        
    - Action: Hit / Skip
        
2. **Model Choice:**
    
    - Initial consideration: PPO or DQN.
        
    - Re-framed as **Contextual Bandit** due to static, fully observable environment.
        
    - Neural-network based contextual bandit with UCB used for first batch.
        
3. **Dataset & Training:**
    
    - Limited dataset → model didn’t fully converge.
        
    - Larger dataset would improve policy learning.
        

**Outcome:** Prototype decision-making agent capable of leveraging sentence and image-level features to make context-aware choices.

---

### **4. Overall Pipeline Flow**

1. **CV Module:**  
    Image → YOLO detection → K-means centroid → Pokémon bounding boxes
    
2. **NLP Module:**  
    Report → Sentence segmentation → DistilBERT classifiers → Pokémon / Intent / Info scores → Aggregation → Paragraph-level features
    
3. **Decision Module:**  
    Aggregated paragraph features → Contextual Bandit → Action: Hit / Skip
    

**Key Notes:**

- Modular approach allowed isolated improvements in CV and NLP without retraining the entire system.
    
- Data augmentation and synthetic datasets improved robustness for edge cases.
    
- Rule-based aggregation compensated for noisy predictions in NLP module.
    
- RL module designed for extensibility with more data; currently prototypical.
    

---

### Pipeline Flowchart
                  +----------------+
                  |  Input Image   |
                  +----------------+
                           |
                           v
                     +-----------+
                     |   YOLO    |
                     +-----------+
                           |
                           v
                  +----------------+
                  | K-means       |
                  | Clustering    |
                  +----------------+
                           |
                           v
             +-------------------------+
             | Pokémon type + Centroid |
             +-------------------------+


                  +----------------+
                  | Input Paragraph|
                  +----------------+
                           |
                           v
                  +----------------+
                  | Sentence Split |
                  +----------------+
                           |
                           v
      +-------------------------------------------+
      | Per Sentence Models:                       |
      | 1. DistilBERT – Pokémon Detection         |
      | 2. DistilBERT – Positive/Negative         |
      | 3. Embedding + MLP/SVM – Info/Confirm/Misc|
      +-------------------------------------------+
                           |
                           v
                +---------------------+
                | Aggregate Scores    |
                | (Mean Prob + etc.)  |
                +---------------------+
                           |
                           v
             +---------------------------+
             | Paragraph-level Features  |
             | (Target Pokémon + Intent) |
             +---------------------------+

didnt use but would have made very robust system

                  +------------------------+
                  | Decision / RL Module   |
                  +------------------------+
                           |
                           v
             +----------------------------+
             | Contextual Bandit (NN)    |
             | Decide Action: Hit / Skip |
             +----------------------------+
                           |
                           v
                  +----------------+
                  | Output Decision|
                  +----------------+
