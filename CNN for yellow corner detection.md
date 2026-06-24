training with albumentations gave very bad results
problem right now - edge cases if corner is in edges of image its not detecting 
added conv head for this 
image 9 pred idk wtf happened here 
add a dataset with close corners atleast 500 images and trian on that

current parameters = 600,00
fps = 567
inference speed = 0.0017s

stopped working on this for now
high level overview:
used depth seperable convolution as the core baseline then a simple convolution head instead of average pooling to detect the edge cases not woking that good but ok i guess
then changed the csv files so that if there are 2 corners then x1 y1 will always be the left one so it doesnt predict both the corners on one corner 

added 2 branches and heads 1 vis head and 1 corner head so they can learn seperately 
modified the loss to mask such that if v2 = 0 dont penalise x2 and y2 
at the end it the loss is coord loss + 2 vis loss where 2 is another hyperparameter

also it seems like the model starts to overfit after 13 14 epochs so i am only training upto that for now

added a scheduler because sometimes model was plateuing on 10th epoch at around val loss = 1 




## YOLO Report

train box loss reduces continuously at a very slow rate of 0.01 every epoch to around 1.4 but model is good it just not that confident in bounding boxes which was expected as the size always changed in the manual labeling in the bounding boxes

cls loss was the main one dropped very fast in first 10 epochs then plateued and continuously dropped till 0.9

dfl/loss decreased continously but at the end of epochs it started to increase a bit ok final was 1.2

for val/box loss it was very random dropped first and then osciallted heavily
cls loss decreasesd constantly
val/dfl loss was also the same as box loss 
precission recall = 80@map0.5
precission recall 50-95 was pretty bad at around 0.3=
f1 score = 0.82
conclusion = the bad score is all related to bounding boxes but f1 and precisiion recall tells us that we are detecting the model correctly without false postives
and test dataset looks very solid
![[results.png]]