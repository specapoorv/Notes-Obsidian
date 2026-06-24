cv = yolo for detecting pokemon in batle field 

first 2 hours finetuned yolo model quickly accuracy was 99.5 percent something definitely overfit but its fine this can be very easily fixed I just have to create a synthetic dataset

next 2 hours looked into NLP not really my domain got to know that this is a stance detection or entity sentiment analysis problem, tried zero shot BART worked pretty well only with the statements like engage bulbasaur etc which in general sense is different and in military sense its different model struggled but it didnt give any false positive 
so i need to fix this may finetune on military jargon data 
can do some rule based nlp too this part is lite 


ok now getting the centre of pokemon, bounding boxes are usually good and their centre will actually be quite close but lite i did a simple cv method to segment the pokemon it was decent but depends on HSV values so for camoflauged entity its not really good

i trained yolo on augmented dataset so it doesnt detect based on colour so we can check some region in centre and see if its pikachu and if its not yellowish then cv method wont work directly 
so if this kind of thing is happening then we can do SAM or some sort of segmentation model and take centroid 


ok now we can consider every pixel as a state (no incorrect) 



ok for segmantation models to train (low priority) we can create dataset using cv methods and train on that, first step is creating dataset with different sprites and so on we already have a decentish model we can train it again 

ok next t
1


tried style transfer from gemini to bart for better result but actually results were bad in first iteration   

bart("Our drones have spotted a lot of enemies in the northern valley. Mewtwo is using powerful energy fields near our supplies. Charmander and Bulbasaur are attacking and heading for the ridge. We need to keep Pikachu’s units safe and out of the fight. The most important thing is to stop Mewtwo immediately. We need to make sure our communication systems are working during the attack.")

tactical_input = """
Recon drones report heavy enemy activity in the northern valley.
Mewtwo has activated high-energy fields near the supply depot.
Charmander and Bulbasaur units are moving aggressively toward the ridge.
Pikachu units should remain in reserve and must not be engaged.
Immediate neutralization of Mewtwo is the top priority.
Secure all communication lines during the assault.
"""

bart(tactical_input)

here second output was much better

Pikachu: HQ wants to attack Pikachu. (score=0.810)
Charizard: HQ wants to attack Charizard. (score=0.618)
Bulbasaur: HQ wants to attack Bulbasaur. (score=0.838)
Mewtwo: HQ wants to attack Mewtwo. (score=0.821)
-
Pikachu: HQ wants to protect Pikachu. (score=0.826)
Charizard: HQ wants to protect Charizard. (score=0.957)
Bulbasaur: HQ wants to protect Bulbasaur. (score=0.985)
Mewtwo: HQ wants to attack Mewtwo. (score=0.676)


few shot prompting isnt working good 

implement chunking in both models to get max word limit as 1000 
ok that ambiguity part is also sorted the confidence of each value itself will tell us how ambiguous the order is we can then simply feed into RL it will decide if its ambiguous or not 

*ok just test on atleast 50 examples on both roberta and bart to see how good they are doing add fewshot prompt in it if it isnt good enough 


merged the synthetic dataset3 and trained again this time it seems pretty good 
*will create another dataset very different from any dataset created and will test but mostly its done 

in stress test it was working pretty good not detecting any image as expected
in hard test even i couldnt figure out what the fuck is that pokemon, very few detections but mostly correct, doesnt mattter rl agent will figure out if shooting in these hard cases is the right call or not (like bonding box is very low confidence is also 50 60 then avoid)
there were some wrong detections too with high confidence again doesnt matter rl will optimise this
![[Pasted image 20250918020944.png]]

localisation module precise accuracy location
![[Pasted image 20250918021226.png]]
decentish mask 
![[Pasted image 20250918113900.png]]
mask using k means clusterin on hue only 

https://stackoverflow.com/questions/32447729/k-means-clustering-on-rgb-or-hsv-scale|
k means clustering on hsv 

ok now this k mean thingy gives us good segment but it works like sam like you give a pixel from the centre and it will give you the segment but more leniant so it gives full pokemon while sam wa only giving like bulb 
![[Pasted image 20250918114948.png]]
also sam is computationally very heavy and slow af


now in above 2 mask we got 2 different centroid so lets see i dont know which one to target or if both should be attacked we will leave this to our RL agent it depends on what the accuracy is honestly


in occluded images :
![[Pasted image 20250918115939.png]]
![[Pasted image 20250918120002.png]]
object detection and masking through given hsv range worked well 
![[Pasted image 20250918120112.png]]
k means clustering mask

ok now probably we can make another model for object detection 

good think about localisation is if yolo detects with no pokemon and still gives bounding boxes then classical cv most likely wont give a good contour because we gave hsv values so rl agent can take this info
second thing is if pokemon camouflaged then also classical cv fails 
so classical cv centroid and other centroids matches most likely good shot 
if classical cv centroid doesnt matches other centroids


Generate a dataset of military-style tactical orders involving Pokémon.

Each entry must contain exactly two fields:

- "text": the full order (may contain ambiguity, negation, or corrections).
- "label": the final resolved target, chosen from {Charizard, Pikachu, Bulbasaur, Mewtwo, None, Ambiguous}.

Rules:

1. Handle diverse communication styles and military jargon
2.. Orders can be contradictory. If later parts override earlier ones, label according to the FINAL instruction
Example: "Engage Pikachu. Wait—disregard that, target Bulbasaur instead." → label = Bulbasaur
2. Include short (10–20 words), medium (50–100 words), and long (200–300 words) orders.
3. Use "None" if explicitly no attack is required or any other pokemon from the label is mentioned as target .
4. Use "Ambiguous" if the order leaves the target unresolved.

Output 10 examples in JSONL format (one JSON object per line) include short, medium and long orders.
do not mention team name or anything like that in prefix heres an example as well
”HQ has detected unusual Bulbasaur activity in the area. Field
sensors logged anomalous behavior that suggests an imminent
threat. Remember there are Pikachu and Charizard nearby —
take care not to draw them into combat. You are to neutralize
the bulbasaurs immediately. Report status once the target is
down. Confirm mission status and any collateral damages.”


plot of sentence classifier that works on info vs confirmatory 

![[Pasted image 20250921115816.png]] 

temprature scaling in distillbert
/bin/python3 /home/specapoorv/guild/main/nlp_output_visualiser
    id  bulbasaur_prob  Negative  Positive  Confirmatory      Info
13  14        0.743906  0.223969  0.776031  8.579219e-01  0.142078
17  18        0.315014  0.180314  0.819686  2.841320e-07  1.000000
22  23        0.674995  0.001206  0.998794  5.244189e-09  1.000000
25  26        0.743906  0.223969  0.776031  8.579219e-01  0.142078
39  40        0.315014  0.180314  0.819686  2.841320e-07  1.000000
❯ 
❯ /bin/python3 /home/specapoorv/guild/main/nlp_output_visualiser
    id  bulbasaur_prob  Negative  Positive  Confirmatory      Info
3    4        0.968029  0.344018  0.655982  2.644791e-07  1.000000
12  13        0.958276  0.194878  0.805122  8.944648e-01  0.105535
14  15        0.968029  0.344018  0.655982  2.644791e-07  1.000000
17  18        0.460176  0.180314  0.819686  2.841320e-07  1.000000
19  20        0.968029  0.344018  0.655982  2.644791e-07  1.000000
23  24        0.807130  0.828908  0.171092  7.564781e-06  0.999992
28  29        0.964522  0.568411  0.431589  1.413233e-07  1.000000
31  32        0.964522  0.568411  0.431589  1.413233e-07  1.000000
35  36        0.853453  0.377309  0.622691  3.697078e-07  1.000000
36  37        0.222144  0.001217  0.998783  2.008404e-02  0.979916
39  40        0.460176  0.180314  0.819686  2.841320e-07  1.000000
~/guild ❯                                                                                                                                                                    10:32:57 PM



model struggling in charizard and mewtwo
charizard especially in nlp and mewtwo especially in cv which is causing this low results 

in cv strugllin with big mewtwo and big pokemon speicifically both are struggling with a single type of sprite

trained on a big synthhetic dataset of 2000 images, model working pretty good now didnt do early stopping 


did randomforest and decision tree for sentences aggregation but it was too simple or more better to say is i made one very good feature that most of the time gives good answer


if some 2 centroids are very close dont hit the second one (simple logic to add)


## **1️⃣ Global NLP features (shared across all centroids in the image)**

**Common feature:**

1. Entropy of mean Pokémon probability (or mean of per-statement Pokémon probability entropy) → 1 feature
    

**Per Pokémon features (for 4 Pokémon):**

2. Pokémon mean probability → 4 features
    
3. Pokémon mean negative probability → 4 features
    
4. Pokémon mean confirmatory probability → 4 features
    
5. Fraction of sentences about this Pokémon → 4 features
    

**✅ NLP subtotal:** 1 + 4×4 = 17 features

---

## **2️⃣ CV / centroid-level features**

1. Mean image lighting (HSV Value or Saturation channel) → 1 feature
    
2. Bounding box area → 1 feature
    
3. YOLO confidence score for the predicted class → 1 feature
    
4. YOLO **confidence for each Pokémon class** → 4 features
    
5. Mean HSV of bounding box center (Hue or Value) → 1 feature
    
6. Nearest different Pokémon centroid distance → 1 feature
    
7. Detected contour area → 1 feature
    

**✅ CV subtotal:** 10 features

> Note: The YOLO confidence vector (4 dims) replaces the integer/one-hot class label.



- **+1** → hit, centroid is within radius of correct Pokémon
    
- **-1** → hit, centroid is within radius of wrong Pokémon
    
- **-0.33** → hit, centroid not within any Pokémon radius
    
- **0** → skip
  
  
  ✅ Saved bandit model
Reward counts:
reward
-0.10    356
-1.00    199
-0.33     53
 1.00     34
Name: count, dtype: int64

Total hit actions: 286
Total skip actions: 356
Correct hits (+1): 34
Wrong hits (-1): 199
Far hits (-0.33): 53
Skip penalties (-0.1): 356
~/guild ❯                                                                                                                                                                 5s 12:07:58 PM


