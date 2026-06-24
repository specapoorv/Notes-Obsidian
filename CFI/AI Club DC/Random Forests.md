they are made from Decision trees, they are more accurate and flexible when it comes to classifying new samples

#### Step - 1
create a bootstrapped dataset, pick random samples from a dataset (of same number) and you can choose more than 1 samples 
#### Step - 2
create a decision tree but only use a random subset of variables at each step for eg 2 variables at each step 
![[Pasted image 20250122224056.png]]
here we randomly selected 2 variables say good blood circ and blocked arteries, then we compared both by classification tree ([[Decision Trees]]) method 
then for the next 2 decision nodes again select randomly 2 from 3 variables and so on
#### Step - 3
go back to step 1 and make new bootstrapped dataset etc create more such trees, ideally create 100s of trees
this variety makes it more effective 

### Using Random Forest
for any new data sample we run the data down all these trees and if its binary, more vote for 1 or 0 then thats the answer

##### Out of the bag dataset
since we were taking random samples for our bootstrapped dataset, some samples might have been left out we can use them to calculate our accuracy in which it wasn't used too (mostly 1/3rd data is left out) we can calculate this and we can change the number of variables for each step then check accuracy etc

##### Terminology 
*Bagging* = bootstrapping data and

### Missing Data and Clustering
#### If missing data is in original dataset
we can just check with some other variable's data we know for eg if y = 1 for most x3 = 0 then missing data is 0 too similarly for some numerical value we can just put the median in the dataset, much better method is by using *Proximity Matrix* 