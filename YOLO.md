### mAP




### NMS
this is when there are multiple boudning boxes around the same object it is a post processing technique that gives only 1 or 2 bboxes
so we do NMS for 1 class 
- **Input**:
    - A set of predicted bounding boxes `B = {b1, b2, …, bn}`.
    - Each box has a **confidence score** (e.g., probability of being a “dog”).
- **Sort**:
    - Order the boxes by **descending confidence score**.
- **Iterate**:
    - Pick the **highest-scoring box** `b*`.
    - Add `b*` to the final output.
    - Compare `b*` with all other boxes:
        - Compute __IoU(b_, bi)_* for each `bi`.
        - If IoU ≥ threshold (e.g., 0.5), suppress `bi` (remove it from consideration).
- **Repeat**:
    - Move to the next highest-scoring unsuppressed box.
    - Continue until no boxes remain.
- **Output**:
    - A reduced set of bounding boxes, one per object.

so it depends on the IoU score if its too low then many objects will be removed and so on 

## YOLO
earlier we used to do sliding window in all proportion and scale and get different images , could be like 10,000 etc and even more then pass all the images to a classification model 
and then basically make bounding boxes, with all the images classification model think its dog or whatever

then came R-CNN
it first created superpixesl (similar pixels formed into 1 pixel) and then it finds similarity between superpixels and from regions then in those regions again similarities like histogram blending etc and then regions are formed (this is called selection search)
then these proposed regions(around 2k) are classified and then we found bounding boxes as well 
so its heriarchial like first classify then bounding boxes

The idea of YOLO is to do everything in one pass of a CNN, hence why it’s called "You Only Look Once". That means a single CNN, in a single pass, has to somewhow find numerous different instances of objects, correctly classify them, and draw bounding boxes around them.

### subtask 1 :
regionalised classification- 
first yolo breaks images into some arbitrary number of regions and then classify all those images at the same time 

now normally we run convolution layers then pooling layers etc and then get a flattened vector which is passed into dense layer or FC layer

but in YOLO, it predicts classes for sub region of images rather than entire image 

first convolution output is flattend like normal but now the output is converted back into a 2D representation of shpae :
S * S * C, S = number of sub regions, C = no. of classes
(we can change both S and C)
![[Pasted image 20250925140943.png]]
![[Pasted image 20250925140935.png]]
this is more effecive than R -CNN because R-CNN has access only to the region proposed by selective search, which can make R-CNN bad at irrelevat background objects
![[Pasted image 20250925143436.png]]

although all cnns face this _perceptive field problem_ but YOLO passes the dense 2D representaion to FC layer so the FC layer can see all the regions and make a decision

### B Box prediction
in theory we could just put predicted regions from the previous step to draw bounding boxes but it wouldnt be good, so yolo predicts bounding boxes as well 

each squaure in S* S grid is assigned a responsibility, if its high then that square is the center of object and must create bounding boxes
On top of the `S x S x C` tensor for class prediction (which we covered in the previous section), YOLO also predicts an `S x S x B x 5` tensor for bounding box prediction.

5 because 
1. Bounding box width
2. Bounding box height
3. Bounding box horizontal offset
4. Bounding box vertical offset
5. Bounding box confidence

so yolo creates **B bounding boxes for each square***
![[Pasted image 20250925144037.png]]
ssentially, this is done by YOLO outputting the `S x S x C` class predictions and the `S x S x B x 5` bounding box predictions all in one shot, meaning YOLO outputs `S x S x (B x 5 + C)` things.



## detailed
- input = RGB image of 448 * 448
- first layer = convolution layer with 64 kernels 7 * 7 size and stride 2
- then max pool of size 2 * 2 with stride of 2
- so finally we have 112 * 112 * 64

and then so many layers stuff but interesitng thing are yolo have lots of 1 * 1 convolutions which is essentially a filter that operates over channel dimenisons


oe design constraint like all other cnns is information bottlneck, throughout successive layer amount of information is reduced 


loss function of YOLO ;
![[Pasted image 20250925163757.png]]
L = Lclass + Lbox
![[Pasted image 20250925163917.png]]
it is like iterating through all S * S grid and multiplying by Iobj, which is 1 or 0 depending on if that grid has an object or not 
so once we get inside an object containing square grid we will calcualate "for all classes, subtract the predicted probability by the actual probability, then square it"
its like finidng probability give x 
```
predicted :
dog = 0.9
cat = 0.05
zebra = 0.05
```
```
actual
dog = 0
cat = 0
zebra = 1
```


![[Pasted image 20250925164422.png]]
![[Pasted image 20250925164444.png]]
![[Pasted image 20250925164451.png]]

here also the same thing we go into a square and add only if object is inside it 
li is also pretty straightforward or x, y its just euclidian distance and for w h its square rooted euclidiean distance
(we will see why sqroot and lambda)
also bounding boxes coordinates is like learning expectation of y given x = linear regression 


![[Pasted image 20250925170155.png]]
this time, we have two separate filters. One for if the bounding box is supposed to be responsible for an object, and one for if the bounding box is not supposed to be responsible for an object.
object confidence is calculating probability of object given x
and this lambda is scaling down the penalty on non object containing cells, essentially we are making our prior such that we assume less importance in non object containing cells

but how will we compute the true confidence score of a bounding box? 

this is done by assigning whatever bounding box happens to have the highest "Intersection over Union" (IoU) 
its  a measure of how weill 2 bounding boxes overlap 
![[Pasted image 20250925171058.png]]

 confidence should be 0 if a bounding box is not responsible for an object, otherwise the confidence should be the IOU of the bounding box with the ground truth bounding box.


### Intricacies
The YOLO loss function takes the square root of the width and height to reduce the impact of larger bounding boxes, thereby making it more important to accurately predict small bounding box sizes.



## Linking with goodfellow
The choice of cost function is tightly coupled with the choice of output unit. Mostof the time, we simply use the cross-entropy between the data distribution and themodel distribution. The choice of how to represent the output then determinesthe form of the cross-entropy function

also we just want to learn a conditional statistic not a full probability distribution 

now we have three loss types in yolo with its own output unit 
in bounding box coordinates we have output units as linear = raw regression
and we assume gaussian distribution with fixed variance so naturally loss = Mean Squared Error
![[Pasted image 20250928101426.png]]
here for all x^, y^ root of w^ and root of h^ we are assuming all 4 random variables have a certain gaussian noise so all 4 are basically MSE only 
so its again negative log likelihood 



object confidence 
this is outputted by sigmoid usnit 
so naturally binary cross entropy

class probabilities 
output softmax here
naturally loss = multiclass cross entropy

Minimizing absolute error on w,hw,hw,h tends to weigh large boxes much more (since area / scale grows quadratically). Representing target as w~=w\tilde{w} = \sqrt{w}w~=w​ makes the loss more scale-invariant: an additive error in w\sqrt{w}w​ corresponds to multiplicative/smaller relative error in area for large vs small boxes. Probabilistically: you can assume Gaussian noise is better modeled on the square-root scale for width/height; NLL → MSE on the transformed variable.


so with all these nuances like lambda in confidence and losses with gausian noise and what not we are making our likelihood 
and if we also assume noise on theta parameters (basically regularisation) that is our prior 

then minimising loss is actually maximising posterior 
![[Pasted image 20250928103654.png]]
p(data/theta) = likelihood that we made through all these losses and lambda etc


## history
### YOLO v1 
full of conv layers and max pooling 
so its creating a prior that features should be invariant to small translations and to rotations and scale etc 
thaths why adding small data augmentation here like 5 degree or something doesnt add up to anything and actually doesnt matter

but in newer architectures these pooling layers were removed and stuff like local receptive field (in yolov8) was added which doesnt have an architectural prior that roation invariant etc so we have to add it in data essentailly adjusting p(data/theta) term 

### YOLO v2
major update was Batch Norm then pooling 
![[Pasted image 20250928105303.png]]
this is what we want to achieve 
what BN does is normalise inside stuff so that smoother likelihood and basically i dont undersatnad much but its like reducing thevariance of posterior giving more stable learning , it also acts as a regulariser 

it also included anchor boxes, so instead of predicting full widht and height, now what yolo v2 did was predict offset from anchor boxes, this is more easier to do (again each anchor is like a prior that says object might be of something like this anchor box w h)

also yolov2 added more 1* 1 convolution layers = this reduces parameters
basically it reduces 3 channels to 1 channel or any number of channels m to n 

### YOlO v3
major stuff was residual connections, yolo v2 had many layers so higher capacity and so larger data 
residual connection = skip connection 

![[Pasted image 20250928112047.png]]
In other words, residual connection does not resolve the exploding or vanishing gradient problems. Rather, it avoids those problems by having shallow networks in the “ensembles”

### YOLO v4 and YOLO v5
i am skipping this one because there wasnt any new probablistic thing it was all engineering tricks for training and convergence like csp etc (cross stage pariatal something)

### YOLO V6
now its anchor free 
(note that model is still fully convolutional and no FC layer so that we dont destroy spatial correspondencce)
they changed the loss function a bit as in adding scale invarince in it  for b box regression instead of MSE (in yolov5 also they changed) 

### YOLO V7 
they added focal loss which focuses more on hard and small objects 


### YOLO V8
- Modern YOLO (v6–v8) is **anchor-free** → doesn’t impose a prior over box sizes / aspect ratios.
    
- Early YOLOs used anchors → baked in prior over typical object shapes.
- Justification: _“Data augmentation is crucial because YOLOv8 no longer relies on anchor priors to guide detection of object scales and aspect ratios; the model must learn this from data_ 
- so we must add varying object sizes, aspect ratios etc 


- YOLOv8 decouples classification and regression → allows independent optimization.
- In early YOLOs, a single head handled class + box → made the network more sensitive to specific distributions in training data.
- Justification: _“Augmentation ensures that both class prediction and localization branches see diverse examples, improving generalization.”_
- so we must add different background and lightining because both layers learns differntly, because earlier there was one loss only so it shared the features, now we have independent optimisation, so now there are 2 conditional distribution or conditional statistic to learn, so its more flexible ofcourse but both head also have various layers so they learn different features 
- now earlier model kind of cheatid since only 1 head, other learned features also were used but now it requires more data to learn more features



- now allthough model has sppf something it still inst scale invariant although it can detect objects at different resolutions 
- - **SPPF** aggregates features at multiple receptive field sizes in a **single layer**.
- Think of it like applying several “virtual filters” of different sizes: small filters detect small objects, large filters detect large objects.
- Unlike old pooling, SPPF **doesn’t downsample aggressively**, so spatial resolution is preserved.
- This is **key for scale invariance**: the network can “see” objects of different sizes in the same feature map.

so in a way yolo v8 is also scale inavraint but for small changes not for very large changes 

- yolov8 also has a PAN neck that basically helps in detecting objects at different resolutions 


but a key important point 
- **C2f + SPPF + multi-scale fusion + multi-heads** → provide **learned invariance**, but this is only as good as the **training data**.
- If the network **only sees low-resolution or small objects during training**, the learned features and heads specialize in that distribution.
- High-resolution or very large objects can **fall outside the “effective receptive field” the network has seen**.
- 
Intuition: the invariance is **soft / learned**, not absolute. The network needs examples across the entire scale and resolution spectrum.

### a) **Feature hierarchy (C2f + backbone)**
- Backbone preserves **fine- and coarse-grained features**.
- Even if part of an object is occluded, the network can **recognize patterns from the visible parts**.
- Multi-scale fusion allows small visible parts (high-res features) to still activate detection.

so yolo inherently has some sort of detection for occluded images but a little bit only so adding occluded objects help posterior more 


now in problems like this Small, translucent objects – Tiny dots with low visibility were often misclassified as charizard
it is because YOLO is inherently local and doesnt have an FC layer to preserve spatial features so model misclassifies these objects if it has never seen it before 
 