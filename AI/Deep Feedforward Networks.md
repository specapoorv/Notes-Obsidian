convex optimisation = theres no valleys or hills in the function we are trying to minimize or maximize so whatever minimum we find will be global minimum

closed form optimisation = we can find a formula that gives us the exact solution without iterstive algorithms

linesr regression could be solved by both clsoed form and convex 
now linear regression or logistic regression works well because their loss functions MSE are convex optimisation problems that is they are guaranteed to find the best solution because convex optimisation 

but obviously linear regression capacity is constrained to only linear functions and also it cant represent interaction between 2 input variables like y = mx1 + x1x2

now to extend linear models capacity such that we can represent non linear functions of x, we apply the linear model not to x but to new $\phi(x)$ 
we can also apply **kernel trick in svm** here 

think of $\phi(x)$ as providing a new set of features describing x or a new representation for x

but how to choose $\phi$ ?
- use something they use in SVM , the kernel trick (Check ML Basics) like RBF kernel
- manually engineer phi whih was the notion earlier but not anymore
- the strategy of deep learning is to learn this $\phi$, here its like hidden layer

earlier they used $\phi$ such that in the end we get convex optimisation only but the 3rd method we give up on convex optimisation because benefits are good
we can still inject prior knowledge, like choose architectures, activation functions etc

advantage is now we need to find the right general function only not the exact function

largest diﬀerence between the linear models we have seen so far and neural networks is that the nonlinearity of a neural network causes most interesting loss functions to become nonconvex
that means we will neeed to use iterative algorithms that merely drive the cost function to low value not necessarily minima

### Cost Functions
in most cases we use max likelihood = cross entropy between training data and models predictions
![[Pasted image 20250824154634.png]]
expansion of the above equation depends on what our p model is 
if p model is normal distribution we find cost function is mean square error

the gradient of cost function must be large and predictable enough to serve as good guide, some functions saturate or flattens this happens because of some activation functions, negative log likelihood usually cancels this like if some output unit are exp (like in softmax or sigmoid) taking log helps undoes it

'One unusual property of the cross-entropy cost used to perform maximumlikelihood estimation is that it usually does not have a minimum value when appliedto the models commonly used in practice. For discrete output variables, mostmodels are parametrized in such a way that they cannot represent a probabilityof zero or one, but can come arbitrarily close to doing so. Logistic regressionis an example of such a model. For real-valued output variables, if the modelcan control the density of the output distribution (for example, by learning thevariance parameter of a Gaussian output distribution) then it becomes possibleto assign extremely high density to the correct training set outputs, resulting incross-entropy approaching negative inﬁnity. Regularization techniques describedin chapter 7 provide several diﬀerent ways of modifying the learning problem sothat the model cannot reap unlimited reward in this way.'

"oh so when my distillbert model was giving extremely high confidence values in classification problem its actually overfitting and that is because it has learned how to control the variance of output"

now obv to fix it we need to add regularisation and stuff but we can also do temprature scaling/dropout etc to produce a more calibrated probability distribution, its doesnt fix overfitting it just make predicted probabilties reflect better likelihood



#### Learning conditional statistcs
instead of learning full probability distirbution p(y | x, theta)

##### functional
a functional is a mapping from functions to real numbers
![[Pasted image 20250824163124.png]]

now we can view our cost function as a functional and then we can use variational calculus we find minima of functional

earlier what we are doing was this 
![[Pasted image 20250824192305.png]]
![[Pasted image 20250824192821.png]]
now to solve this we use variational calculus 

now using this method it gives us 2 results that are both an optimisation problems
![[Pasted image 20250824163642.png]]
above equation we had to solve and below is the result
just like we were optimising f(x) and getting parameter
here we are optimising functional and getting f(x)
and dependeing on the choice of loss our functional is defined which gives us function

but why this functional viewpoint?
The book is saying: step back.  
Instead of thinking “I’m tuning parameters,” think “I’m searching for the best function f.”

- The cost functional J[f] tells us how good any function is.
- Then:
    - MSE → best function is the **conditional mean**.
    - MAE → best function is the **conditional median**.
    - Cross-entropy → best function is the **true conditional distribution** p(y∣x)p(y|x)p(y∣x).
This way, we see **what statistic of the data distribution the loss is pushing us to learn**.

so now instead of only thinking parameter
say we had unlimited data then if i chose any function what function would minimize the loss most
thats what functional is telling us

so it will actually tell us what our model is trying to learn towards

if we took loss as mean squared error
then best function is conditional mean, that means model will try to learn averages
loss choice determines what statistic your network is learning
### Output Units
choice of cost function is very much dependent on choice of output unit

#### Linear units
this is with no activation function, given features h 
y = W(h) + b
this gives the p(y/x) = N(y ; y^, I)
now if we maximise log likelihoog it gives mean square error

we found this probability by assuming that y must have some guassian noise around it that is given x y must be distributed in a gaussian fashion because of noise

so we arent saying output is exactly y given by linear unit but must have some noise and there is that probability model is assumed which basically gives the loss function = MSE

if we had assumed laplacian noise we would have gotten L1 loss
if categorical noise we would get cross entropy loss

#### Sigmoid Units
if we want to output binary value obviously the probability will follow bernoulli distribution over y condition on x

suppose we used linear unit and threshold its value between 0 and 1
this would give us a valid distribution but gradient descent with this wont work 
any times its above 0 or 1 slope is 0 
thats why sigmoid is used




