its a supervised learning algorithm for _classification_  and _regression_ 
it uses simple if else statements to approximate target variable
[[Random Forests]] based on this
if decision tree classifies things into categories = classification tree
if it predicts numerical values = regression tree

### terminology -
very top is called root node 
next node if it has 2 more nodes down = decision node
next node if it has no nodes = leaf node
# Classification Tree

## Creating our tree from raw data
say we have this data
![[Pasted image 20250117171250.png]]
to select our root node from these 3 varriable we will see how well only 1 variable approximates green variable, we will first create a simple tree say if loves popcorn then how many loves cool as ice and so on
 ![[Pasted image 20250117171646.png]]
now here if both yes and no have some number they are called _impure leaf nodes_ here 
![[Pasted image 20250117171918.png]] this leaf is _pure leaf node_  
now intiutively soda variable is better approximating but lets quantify how good it is

### Gini impurity
![[Pasted image 20250117175732.png]]
we will calculate gini impurity for right leaf as well and calculate the final *weighted* average of both 
for calculating numeric and continuous variables(here age) we will need to do this method 
> first we will take average of adjacent data items (eg 7 and 12 = 9.5) then create a root node 
> age < 9.5  (eg) then again true or false
> ![[Pasted image 20250117180148.png]]
> do these for all age data and select the root node with lowest gini impurity that i *0.343* 
> ![[Pasted image 20250117180246.png]]


now we have gini impurity for all 3 variables lowest one is Loves soda so that becomes our root node
now its not like second lowest is age so age would be next decision node
we will first create soda node then go down the node say we went down true side now our data is reduced and only data with loves soda exists so we have to again calculate gini impurity for age and popcorn variable 
 
*Note after going down loves soda if any node pure then it is a leaf node and its final*
our final decision tree comes as 
![[Pasted image 20250117180847.png]]
see theres no popcorn variable because age node gave only leaf nodes (pure nodes) and no impure or decision node

#### overfitting problem
here leftmost leaf node only has 1 No and so model is not confident enough to give No since only 1 person data we have that is it is overfitting model 

fix? == [[Pruning]]   
alternatively we can limit all the leafs to have atleast say 3 people
we can test different values by using cross validation


## feature selection and missing data

# Regression Tree
each leaf represents a numeric value
we start like this - 
![[Pasted image 20250122135445.png]]
we have a data of drug dosage(mg) and drug effectiveness we start with less than 14.5 mg and take average of all values there and so on..

## Building From Scratch
![[Pasted image 20250122140118.png]]
for root node we can take any 2 values lets do by taking smallest 2 values after that we will calculate *residual* 
![[Pasted image 20250122140504.png]]
after this we will sum the squares of all the points residual 
we will do the same thing for all points and find best root node in which residual is minimum

in theory instead of taking average of effectiveness in say if dosage is less than 14.5 we can create another node by same calculating doasage < 11.5 and do it again and again until we get single value in a domain but then it will *overfit*  
after going down the root node we will again see the lowest squared residual for that domain and do the same thing
### building tree for more than 1 features
we will compare all the features by calculating their sum of squared residuals for root node and take lowest one
then do the same for reduced data points again and again and when a leaf has less then some threshold observations we will stop and predict the average of its values 