what seperates ML from optimisation is that we want the generalisation error (also test loss/error) to be as low as possible

but how can we reduce the test loss because model never saw that data 
(i mean error after deployment so we dont have test data) 
so we use statistical methods to get *generalisation bound* from *train loss* 

with some assumptions that we have a data-generating process and all the assumptions in it is *i.i.d* 

so an ML algo should make the training error small and also the make the gap b/w training and test error small 

**underfitting** = training loss high
**overfitting** = gap btw these two is high 

# Capacity 
capacity is the ability of the model to produce any imaginable function
so functions are in this set called capacity 
- Hypothesis space
	we restrict ourselves to a set of possible functions called hypothesis face
	the set of functions that learning algorithm is allowed to select as its solution
	like we have y = b + wx, we can also make it y = b + w1x + w2x^2
	etc...
- Representational capacity 
	model specifies which family of functions the learning algotirhms can choose from, so this is the representational capacity
	so here functions are in this set called representational capacity 
- effective capacity 
	imperfection of optimisation algorithm, effective capacity is less than representational capacity

something called occams razor helps us for choosing the best hypothesis lite only

statistical learning theory provides various means of quantifying the models capacity that is how can we quantify the representational capacity

### VC Dimension 
measure the capacity of binary classifier
its defined as being the largest possible value of m for which there exists a training set of m different x points that the classifier can label 

result is = the discrepancy between training error and generalization error is bounded from above by a quantity that grows as the model capacity grows but shrinks as the number of training examples increases

and they are not used in real life etc because its difficult to determine the effective capacity because we have little theoritical understanding of general nonconvex optimization problems

we must remember that while simpler functions are more likely to generalize (to have a small gap between training and test error), we must still choose a suﬃciently complex hypothesis to achieve low training erro

![[Pasted image 20250802024747.png]]


for non parametric models that dont depend on weights like KNN it stores all the inputs and just check the nearest
so essentially it has effectively infinite capacity (can fit any dataset) but it can operfit
and more the data points better it generalises more (because generalisation gap decreases)

a parametric algorithm wrapped inside another alogorithm that controls the parameters of wrapped algorithm is also called _non parametric_ 

#### Bayes Error
even a perfect model = __oracle__ that knows the true distribution p(x,y) will make mistakes due to noise in test
this error we get in testing = generalisation error is called _bayes error_
so bayes error = minimum possible generalisation error = __lower bound on generalisation error__

train error lower bound is 0 
and without regularisation 
__train error is always less than generalisation error__

this all matters because learning != copying outputs its = finding p(y/x)

so KNN will have bayes error when we give it 

if we get training error lower than bayes error then we are sure now that if we give infinite examples generalisation error will converge to bayes error 
but if model complexity remains same then training error itself can go up too 
so if we increase complexity with data then we got the __oracle__ essentially

![[Pasted image 20250802142731.png]]
this graph demonstrates the difference between optimal capacity model and less capacity model
after feeding more data training error increased because of lack of capacity 
also test error decreased more rapidly in test in optimal capacity 

but this is only when capacity was lower (underfitting)
### No Free Lunch Theorem (NFL)
if you think about it logically we cant say for certain about unseen data without looking at the data
so with finite examples its logically incorrect to say that model will generalise

but what ml says is that we only give probability that is it promises to find rules that are probably correct about most members of the set they concern

but **NFL states that no algorithm is better than any other** with some assumptions like without assuming anything about data distribution
if we consider all the target functions as equally likely 
then averaged over all possible target functions no algorithn generalises better

It says:

> **Without assumptions about the data-generating process, you can't expect to generalize.**

So we **must inject structure** (bias):
- CNNs assume locality and shift-invariance in images.
- Transformers assume sequences with self-attention are meaningful
- Linear regression assumes linearity.

TL;DR
no algorithm is better if we know nothing about data 

### Regularisation
so far we have only discussed about changing the capacity by changing hypothesis space
but we can also change identity of those functions that is what kind of functions to allow to draw solutions from as well as controlling the amount of a specific kind of function

#### Weight Decay
![[Pasted image 20250802143414.png]]
we add another term that expresses weights to have smaller squared L^2 norm
larger $\lambda$ means smaller the weights
![[Pasted image 20250802143725.png]]
this is an ex of a 9 degree polynomial example

so using weight decay we are expressing our preference
with excessive weights we expressed linear functions preference
because if large lambda we are essentially penalising large weights so a degree 9 polymial will try to reduce its weights to reduce error (when lambda is high) and hence expressing the preference over linear functions 

**Regularisation is intended to reduce generalization error but not its training error**

NFL has made it clear that there is no better form of algorithm and hence regularisation 

### Hyperparamters and Validation sets
why do we set hyperparameters and why not model choose its own hyperparameteer?
because then it will choose the hyperparameters that increases model capacity always which leads to overfitting (see the graph)

thats why we use validation sets to calculate generalisation error during training

#### Cross-validation
The most common of these is the k -fold cross-validation procedure, in which a partition of the dataset is formed by splitting it into k non overlapping subsets. The test error may then be estimate by taking the average test error across k trials

we will come back to this in 

## Estimators, Bias and Variance

### Point Estimation
its the attempt to provide the best prediction 
so we take i.i.d m data points now any point estimator is function of this data
![[Pasted image 20250807220918.png]]
a good estimator function g will return the value theta hat close to the true value  of parameter that is theta

similar to point estimation we try to estimate the function that is called **function estimation**

### Bias
![[Pasted image 20250807221227.png]]
note that theta is the parameter that is used to define the data generating distribution
an estimator is _asymptotatically unbiased_ if bias = 0 as m goes to infinity

##### Example of Bernoulli distribution
we take a distirbutions samples, our parameter theta is the mean used to define this distribution 
![[Pasted image 20250807221612.png]]
we can take our theta hat as the estimator of mean 
and the g function as 
![[Pasted image 20250807221524.png]]

if we calculate expectation of this function
![[Pasted image 20250807221626.png]]

we get that this is an **unbiased estimator**

also if we calculate for variance estimators
this estimator ![[Pasted image 20250807225356.png]] is biased
and this estimator ![[Pasted image 20250807225418.png]] is unbiased

While unbiased estimators are clearly desirable, they are not always the “best” estimators.


### Variance and Standard error
earlier we calculated if estimator is bias or not 
now we are calculating estimator's variance (not bias of variance estimator)

Standard Error is ![[Pasted image 20250807230111.png]]
std deviation divided by root{m}

Even if you have an **unbiased estimator of the variance**, taking its square root does **not give an unbiased estimator of the standard deviation**.

![[Pasted image 20250807225947.png]]
 but we underestimate less if we have more data 

since s (std deviation) itself is underestimated then obv standard error is also undersestimated


but whats the use of this ? its used in central limit theorem!

we estimate generalisation error by computing sample mean of error on test set
now this estimation's accuracy is determined by number of samples

we can use CTL to estimate how confident we are in the accuracy of our estimation if we want 95 percent confidence interval 

> “There is a 95% chance that the **true mean** lies within the range:”

![[Pasted image 20250807230931.png]]
SE is standard error

but there are some caveats we will discuss this later [[link here]]

### Bias Variance Tradeoff
bias and variance measure two diﬀerent sources of error in an estimator. Bias
measures the expected deviation from the true value of the function or parameter.
Variance on the other hand, provides a measure of the deviation from the expected
estimator value that any particular sampling of the data is likely to cause

 to negotiate this tradeoff we can practically use CV score and determine from there 
but theoritically we need to minimise the MSE of estimated
![[Pasted image 20250807231638.png]]

![[Pasted image 20250807231649.png]]

when we consider generalisation error as the mean square error then when we increase the capacity it increase the variance and decrease bias

##### Consistency 
![[Pasted image 20250808020037.png]]
![[Pasted image 20250808020056.png]]
read this again couldnt understand

but in nutshell consistency tell us if both bias and variance are low or not when increasing samples
while asymptotic unbiasedness only means bias vanishes

## Maximum Likelihood Estimator

we do this to determine the values of the parameters of model. those parameters maximise this likelihood 

we saw different estimators above right this is one of them but very useful

Goal of MLE:
> **Find the parameters of a model** that make the **observed data most probable.**

lets say we observed 10 datapoints, each data representing the length of time in seconds that it takes a student to answer a specific exam question

![[Pasted image 20250808161630.png]]

now lets say we assume this data came from a gaussian distribution 
![[Pasted image 20250808161738.png]]
so we have to find the parameters that maximises this 
the value we find are called **Maximum Likelihood Estimates (MLE)**

now we know probability of getting a data point = x is this (in normal distribution)
![[Pasted image 20250808162024.png]]

so we have to calculate the probability of getting point x1 x2 x3.. so on 
we assume all are i.i.d to make our life easier 
now we just have to multiply the probabilities to get joint probability distribution dependent on myu and sigma
![[Pasted image 20250808162236.png]]
ok now we got the probability distribution of this observed data dependent on parameters

![[Pasted image 20250808162553.png]]

we are maximising this because we saw this data and thus its probability must be higher for it be manifested

but maximising this is computationally expensive

so we take log and maximise _Log Likelihood function_
we use **expectation maximisation algorithms or Least square minimisation** to calculate solution to this

### Maximum Likelihood vs Maximum Probability
![[Pasted image 20250808163005.png]]
_P(data; μ, σ)_ means _“the probability density of observing the data with model parameters μ and σ”_
_L(μ, σ; data)_ means _“the likelihood of the parameters μ and σ taking certain values given that we’ve observed a bunch of data.”_


we can do a small modification in log likelihood to make it expectation
![[Pasted image 20250808164713.png]]
normally we calculate expectation of random variable x
but here we are calculating expecation of E(f(x)) 
![[Pasted image 20250808165346.png]]

now we take another assumption 
- first was i.i.d
- second is emprical distribution that is $p_{data}(x_{i})$ is 1/m, m is total samples
this we also did because 
![[Pasted image 20250808170344.png]]

so the above black photo makes sense 
why all this though? hold it it will make sense

![[Pasted image 20250808175806.png]]
since we need to minimise this KL divergence and since we cant really change anything about the expectation of the log p data (x) 
we can only maximise the log p model (x) to  minimizes KL

![[Pasted image 20250808180137.png]]
this first term is called **cross-entropy** = $E_{x~p_{data}}[-\log p_{\theta}(x)]$ 
minimizing this KL divergence corresponds exactly to minimizing the cross-entropy between the distribution

theres a misconception between definitions of cross entropy 
the correct definition is

#### Cross Entropy
Entropy measures uncertainty 
For a probability distribution p(x) the **entropy** is:
$H(p)=−∑p(x)log⁡p(x)$

this is just the 2nd expectation opend up

cross entropy is comparing 2 distributions, True distribution and model's distribution 

![[Pasted image 20250813062447.png]]

this is also we have just opened the first expectation term in kl divergence 

now if we look at KL divergence it is actually 
cross entropy - entropy of true distribution 
(note that pdata is true distribution)

now it is obvious that weather we minimise KL divergence or Maximise likelihood, it will only change theta
but its better if we do it through KL divergence because we can minimise it to zero 

### Conditonal Log Likelihood and MSE
earlier we had a distribution p(x ; theta) and we had to find suitable parameters
now we have a conditional distribution that is to find suitable parameters for given conditional distriution p(y/x ; theta)

![[Pasted image 20250813063341.png]]

now think about linear regression 
instead of producing a single prediciton y hat, we now think of the model as producing a conditonal distribution p (y/x) 

lets derive this 
(derivation gaand faad tha i will come back later pg 130)
conclusion is
If you assume
$p(y|x) = \mathcal{N}(y; \hat{y}(x;w), \sigma^2))$

with fixed variance, then **maximizing the conditional likelihood** is _exactly the same_ as **minimizing mean squared error**.

That’s why linear regression from a probabilistic viewpoint gives the same algorithm you already know.


### Properties of Maximum Likelihood

- best parameter's estimator asymptotatically (if data goes to infinity)
- consistent

but obv these works only when true distribution lies within capacity of model
and true distribution must correspond to exactly 1 value of theta

because - Maximum likelihood can still recover the **right distribution**
- But it **can’t tell which parameter value** actually generated the data — if the parameters are not unique.

## Bayesian Estimation
![[Pasted image 20250813073423.png]]
bayesian perspective is quite different we respresent our knowledge of theta using the prior 
earlier we were doing frequentist perspective = true parameter value theta is fixed but unknown and that our estimate is random

but in bayesian we see that dataset is directly observed and so is not random but the true parameter must be random variable (because its uncertain)

now we take a prior usually with higher entropy (uncertainty) because we havent yet observed the data
then we observe the data calculate likelihood 
and using bayes rule calculate posterior

usually what happens is prior could be uniform or gaussian distribution with high entropy but observation of data causes posterior to lose entropy and concentrate

and when we are making estimate using our model too since we get a distribution of parameters we take average over all predictions given by all parameters

this protects against overfitting 

but there are cons because posterior depends on prior and prior depends on human judgement this could be problematic

concluding  = bayesian methods work well for lower data but suffers when larger data because of computational cost



