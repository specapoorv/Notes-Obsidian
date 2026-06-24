# Ridge (L2) Regularisation
normally we will minimise MSE or whatever the cost function is but that might overfit the model or high variance to avoid this we can introducing Ridge Regularisation to increase a little bias and reduce variance 
![[Pasted image 20250205195103.png]]
in L2 Regularisation this is our cost function and we have to reduce it 
now see what happens to minimise this cost function we'll need to minimise the slope too hence slope will decrease by some amount which is controlled by $\lambda$ 
as you increase lambda slope will decrease more as that term is now more valuable and need to be minimised

so as lambda increases our model depends only on bias and less on weights
lambda low ![[Pasted image 20250205205745.png]]
lambda high ![[Pasted image 20250205205801.png]]
blue is the ridge regression line

now how to choose best $\lambda$ best is using Cross-Validation usually 10fold cross validation


## Feature Selection using Lasso Regression


