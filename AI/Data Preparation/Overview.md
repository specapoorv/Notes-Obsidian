main goal here is to 
- collect the data 
-  clean the data
-  data transformation
-  data reduction
- exploratory data analysis 


#### data leakage
one of the very imp thing is data leakage, we need to ensure whatever processing we do doesnt affect the test or val dataset
because then we will get wrong model accuracy and that means wrong model itself

what i mean here is test dataset should not indirectly know something about train 
like say if we normalised the whole dataset then we need to know global max and min so if we did this before the split on the whole dataset then the test split also knows about the train's dataset 

solutions : always do split first and then do the same processing on all the splits seperately

