gpt version of my report for refining etc (original : `link`)
---

# Hackathon Report

---

## CV Module

- **Approach:**  
    I decided to use **YOLO** for the first iteration. The dataset was already provided, so I augmented it and trained a model. Accuracy on the test set was good, which was expected since train and test distributions were similar. This confirmed that the CV part can be handled reliably with object detection models.
    
    - Alternative CV models like **DeTR** could improve robustness but were low priority due to dataset size and time constraints.
        
    - Since the problem statement mentioned no overlapping entities, YOLO was a solid choice.
        
- **Segmentation Approaches:**
    
    - HSV-based CV segmentation works for obvious colors (e.g., Pikachu yellow) but fails with camouflage.  
        ![[Pasted image 20250923205335.png]] and add k cluster point also
        
    - SAM and other segmentation methods are heavier (~30s per centroid) and might only segment parts, not the full body.  
        ![[Pasted image 20250923205228.png]]
        
    - Approach: If center color matches (e.g., yellow for Pikachu), use HSV masking and centroid by contour; otherwise, use segmentation models.
        
- **Centroid Detection:**
    
    - Started with manual HSV ranges for Pikachu, Bulbasaur, Mewtwo, Charizard.
        
    - Found it **too brittle** due to color variation and background interference.
        
    - Switched to **K-means clustering**, using the **center patch hue** to select the correct cluster for the Pokémon body.
        
- **Dataset Generation for Robustness:**
    
    - Collected a variety of sprites, including fan art.
        
    - Added augmentation and occlusions:  
        ![[Pasted image 20250923205309.png]]
        
    - Changed HSV values to simulate camouflage and lighting variations.
        
    - Added different background sizes and empty scenes to avoid hallucinations.
        
    - Trained **model2** with **synthetic dataset 1 + original dataset**, stress-tested for robustness:  
        ![[Pasted image 20250923204505.png]]
        
- **Challenges & Solutions:**
    
    - Curriculum learning issues: finetuning on original then synthetic dataset failed due to catastrophic forgetting.
        
    - Large objects: YOLO struggled with objects bigger than seen during training.
        
    - Small, translucent objects: Tiny dots were often misclassified.  
        ![[Pasted image 20250923204316.png]]  
        ![[Pasted image 20250923204354.png]]
	    ![[Pasted image 20250923215623.png]]
    - Solution: Created additional synthetic datasets (datasets 3, 4, 5), merged with original data (~2000 images).
        
    - Trained YOLOv8m for 25 epochs → satisfactory results:  
        ![[Pasted image 20250923204830.png]]  
        ![[Pasted image 20250923204957.png]]
        

---

## NLP Module

- **Initial Attempts:**
    - Zero-shot classification using **BART-NLI** and **RoBERTa-NLI**.
    - Rule-based helper and entity-specific embeddings were onsidered.
    - BART and T5 zero-shot attempts for ambiguity detection failed due to:
        - Small dataset (~500–1000 labeled examples).
        - Large seq2seq model not ideal for classification.
        - Overfitting risks.
- **Shift to Lightweight Models:**
    
    - Chose **DistilBERT** with **LoRA** due to low dataset size and limited token length.
        
    - Problem: Reports were noisy, repetitive, and contained multiple synonyms for same Pokémon.
        
    - Solution: **Sentence-level classification** + aggregation for paragraph features.
        
- **Dataset Creation & Labeling:**
    
    - Created datasets with prompts and augmented using `nlpaug`.
        
    - Identified three sentence types:
        
        1. Confirmed instructions → highly predictive.
            
        2. Scout reports → informative but not decisive.
            
        3. Misc/procedural → irrelevant.
            
    - Binary classification: Misc vs Info.
        
    - Multi-task classifier:
        
        - **Pokémon head** → detects Pokémon mentioned in the sentence.
            
        - **Intent head** → classifies intent (positive, negative, neutral).
            
    - Visualization showed Pokémon detection worked; hostility detection was unreliable:  
        ![[Pasted image 20250923205851.png]]
        
- **Final Pipeline for Sentence-Level Features:**
    
    1. **DistilBERT – Pokémon detection**
        
        - Input: sentence
            
        - Output: Pokémon entity present or not
            
    2. **DistilBERT – Positive/Negative**
        
        - Input: sentence
            
        - Output: Target-relevant (positive) or harmless (negative)
            
    3. **Embedding + MLP – Info vs Confirmatory vs Misc**
        
        - Input: sentence embeddings
            
        - Output: Info, Confirmatory, or Misc
            
    4. **Embedding + SVM – Info vs Confirmatory**
        
        - Input: sentence embeddings
            
        - Output: Info vs Confirmatory
            
    
    - Applied **temperature scaling** for more realistic confidence scores:  
        ![[Pasted image 20250923214156.png]]
        
- **Paragraph-Level Aggregation:**
    
    - Tried probabilistic finite state machine & Bayesian networks but infeasible due to time and combinatorial explosion.
        
    - Designed a **handcrafted aggregation rule**:
        
        ```
        (mean_prob + mean_neg_prob) * log(n_sent + 1)
        ```
        
        - Only considered sentences with Pokémon probability > 0.2.
            
        - Scaled by sentence count to weigh more evidence:  
            ![[Pasted image 20250923210713.png]]  
            ![[Pasted image 20250923210934.png]]  
            ![[Pasted image 20250923211023.png]]  
            ![[Pasted image 20250923211335.png]]
            

---

## Reinforcement Learning (RL) Module

- RL considered for scoring and decision-making (e.g., whom to attack, ammo management).
- created these features 
    ![[Pasted image 20250923214816.png]]
	now i considered it contextual bandit problem, initially thought of PPO etc but without good labeled dataset theres no point,
	so these features were State, and action either to hit or to skip and we use similar reward function as with problem statement
	so i used Neural network based contextual bandit with UCB 
	and basically for first batch of data that i generated and augemnted it wasnt good, but model would have converged if more dataset was given, looking at the remaining time i left this approach

