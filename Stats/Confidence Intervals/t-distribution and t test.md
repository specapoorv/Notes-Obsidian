used when 
- small sample sizes (n < 30)
- unknown population std deviation

its like normal distribution but it has heavier tails = higher kurtosis

it has only one parameter = degrees of freedom 

 t-distribution comes from the idea of modelling normally distributed data without knowing the population’s variance of that data.

if we had variance we would simply 
![[Pasted image 20260423153449.png]]

but we dont so we do this
![[Pasted image 20260423153428.png]]
where S is sample variance which is also a random variable

- The numerator is normal.
- The denominator involves a chi-square variable.
- The ratio of the two produces heavier tails

![[Pasted image 20260423154049.png]]
n-1 because of bessels correction 
and this sample variance is a random variable coming from Chi-square distribution

![[Pasted image 20260423154302.png]]



As the DOF increases,the difference between the T-Distribution and the Standard Normal Distribution become smaller and smaller

For more that 100 DOF ,the standard normal distribution (Z) provides a good approximation to the T-value

>note that z distirbution is just standard normal distribution
>
>![[Pasted image 20260423153749.png]]



![[Pasted image 20260423153809.png]]


dof = n - 1, n is number of samples

# T test
https://www.scribbr.com/statistics/t-test/

_t_ test example
You want to know whether the mean petal length of iris flowers differs according to their species. You find two different species of irises growing in a garden and measure 25 petals of each species. You can test the difference between these two groups using a _t_ test and [null and alterative hypotheses](https://www.scribbr.com/statistics/null-and-alternative-hypotheses/).

- The null hypothesis (_H_0) is that the true difference between these group means is zero.
- The alternate hypothesis (_H_a) is that the true difference is different from zero.

A t test can only be used when comparing the means of 2 groups
if more than 2 groups -> ANOVA or post-hoc

t test only works when data ->
1. are independent
2. are (approximately) [normally distributed](https://www.scribbr.com/statistics/normal-distribution/)
3. have a similar amount of variance within each group being compared (a.k.a. homogeneity of variance)

if it doesnt fit then -> Wilcoxon Signed-Rank test for data with unequal variances 

### Types of T test
#### One-sample, two-sampcle, or paired _t_ test
![[Pasted image 20260423164540.png]]

#### One-tailed or two-tailed _t_ test?

- If you only care whether the two populations are different from one another, perform a **two-tailed _t_ test**.
- If you want to know whether one population mean is greater than or less than the other, perform a **one-tailed _t_ test.**

_t_ test example

In your test of whether petal length differs by species:

- Your observations come from two separate populations (separate species), so you perform a two-sample _t_ test.
- You don’t care about the direction of the difference, only whether there is a difference, so you choose to use a two-tailed _t_ test.


![[Pasted image 20260423171646.png]]


