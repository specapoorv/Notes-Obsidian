(Apoorv Shah)
# 2
1) i am the type of guy who spends half of his time in answering this question and still writes this :')
2) I am very interested in AGI and ASI development and how it is going to be aligned, reinforcement learning was very good but not sufficient enough to safely develop AGI
   I want to use neuro and try to add consciousness in AI systems that could also probably help in black box problems
   3rd i look forward to developing brain cells for computation
3) CFI - AI Club, Cysec(seeing my progress i dont think i will make it into cysec💀)
   ECell - Startup Services or Events & Networking

**Technical Questionnaire**
#  3.1
> 1. Data Augmentation, we can modify our images by changing orientation scaling, brightness, contrast, pepper salt noising, perspective transform etc to make more data.
> 2. Synthetic Data, by using real images we can generate synthetic images with different poses, facial expressions, background, illumination, different hairstyles even including things like glasses, hats.

>other challenges could include model recognising a physical photo as real person and hence wrong attendance, solution to this can be texture or depth etc based feature extraction (not going deep into them in how they work)
#  3.2
{1}
 >without an activation function, this neural network is just a linear regression model with no use of hidden layers as  a2 = w2(a1) + b2  = w1w2(a0) + (w2b1 + b2) == w(a0) + b 
 > 
 > thus its not actually able to approximate to our complex Target function that could be non linear
 > by using activation function like sigmoid, tanh, relu(or leaky relu) we can add non linearity




{2}
>sigmoid adds non linearity for high values of a0 it gives 1 and for low(or negative), 0     $\sigma$ = $\frac{1}{1 + \exp(-z)}$ 
> so depending on value of a0 a particular neuron will be fired or not can be decided, 
> it can also be used for binary classification problems 
> similarly we can use Relu to not allow negative valuess of a1, hence include piecewise fuctions that can modify into complex function 
> 
> eg to explain more (just give it a look) - [need of activation function](https://drive.google.com/file/d/1rk7MOEDQgS5jiaOQ3fwuF5GwM5ATg0Rh/view?usp=sharing)


{3}
> A. ![[Pasted image 20241019094232.png]]
>
>so here's non linearity is definitely there, and its very similar to tanh function, but for higher values of x it just gives 0, so this can be used as activation functions for some particular hidden layers where we need neuron to only fire when value is in a particular range,
>
lets say theres an image in which we need model to find objects that are less represented (paranomal activity detector lol) so we can find pixels with less opacity(alpha) that could potentially be ghost like stuffs

>B.
>using this to predict probability wont be good since range is (-0.36,0.36) we need the range to be (0,1) for probability and for higher values of x (or lower) its being suppressed
>
another problem is that the slope of our function decreases and so backpropogation would be very slow 
>![[Pasted image 20241019101246.png]]
>$$\textit{f(x) = |x|exp(1-|x|)}$$
 this now gives range as (0,1) and so like this neuron will now for a particular range of values will fire or give near to 1 value


#  3.3


{1}
> $$ \overline{y} = (1.64661654)\textit{x} +(-3.48947368) $$
where $\overline{y}$  is the predicted value by solving the two equations (found by minimising the mean Square errors) (first partial derivatives = 0)
$$ w \sum_{i=1}^{m}x_i + bn = \sum_{i=1}^{m}y_i$$$$ w\sum_{i=1}^{m}x_i^2 + b\sum_{i=1}^{m}x_i = \sum_{i=1}^{m}x_iy_{i} $$
(calculation below)
![[Pasted image 20241020232803.png]]
{2}
>for $x = 10$  $\overline{y}=12.97669173$  we can just put x in the above value and find or we can use model.predict since both have same w and b
>![[Pasted image 20241021074441.png]]

{3} [colab link](https://colab.research.google.com/drive/1uvGnBxsJaluu8H0sCwzbd-BIgevv5e96?usp=sharing)
>B.![[Pasted image 20241019201334.png]]
C.  => if we increase the degree then our model will start to fit more accurately
>for  degree =1 loss = 68.8 and it decrease significantly till degree = 10 to 1.18
>but there's a catch (see below)
>D.
>increasing degree to 2 loss was 1.3 and it was an ideal fit but in degree 10 model now started to overfit, so increasing degree is not always favourable, since our model would do good on training data but in test data it wont do good.

> eg : lets calculate for E = 13.5 W should be between 16 and 20 for degree = 2 
>  $\overline{y}$  = 17.4
> but for degree = 100  $\overline{y}$  = 10 which is very wrong

#  3.4
>{1}
>removing the stop words (the, and) and doing some basic normalisation (idk how to use models for this) 
>Unique words >
>IIT M - freshi, put, intro, no, enthu, junta, only, machan, go, thulp, exam, lite, 
>Non IITM -  student, introduced,![[Pasted image 20241020143612.png]] themselves, very, enthusiastic, people, brother, ace, test, stay, calm 
![[Pasted image 20241020143612.png]] 
a Bow representation
so Total Unique words occuring in IITM Lingo = 13
 in non iitm lingo = 11
 
 > frequency of all iitm unique words is 1 except 'put' which occurs 2 in IITM Lingo Dataset
 > 
 > P(Word/ IITM Sentence) = 1/ 13 and P(put/IITM Lingo)=2/13 = 1

>frequency of all non iitm unique words is 1 
 > P(Word/non- IITM Sentence) = 1/11
 
 >P(IITM)= 2/4 =1/2 and P(Non IITM)=1/2 since there are 4 sentence and 2 each of iitm and non ittm

{4}
for 4. question since there are new words we will do Laplace Smoothing
Words = [da, put, peace, thulp, quiz] (after preprocessing)

|              | iitm | non iitm | P(w/IITM) | P(W/Non IItm) |
| ------------ | ---- | -------- | --------- | ------------- |
| freshi       | 2    | 1        | 2/39      | 1/37          |
| put          | 3    | 1        | 3/39      | 1/37          |
| intro        | 2    | 1        | 2/39      | 1/37          |
| no           | 2    | 1        | 2/39      | 1/37          |
| enthu        | 2    | 1        | 2/39      | 1/37          |
| junta        | 2    | 1        | 2/39      | 1/37          |
| only         | 2    | 1        | 2/39      | 1/37          |
| machan       | 2    | 1        | 2/39      | 1/37          |
| go           | 2    | 1        | 2/39      | 1/37          |
| thulp        | 2    | 1        | 2/39      | 1/37          |
| exam         | 2    | 1        | 2/39      | 1/37          |
| lite         | 2    | 1        | 2/39      | 1/37          |
| students     | 1    | 2        | 1/39      | 2/39          |
| introduced   | 1    | 2        | 1/39      | 2/39          |
| themselves   | 1    | 2        | 1/39      | 2/39          |
| very         | 1    | 2        | 1/39      | 2/39          |
| enthusiastic | 1    | 2        | 1/39      | 2/39          |
| people       | 1    | 2        | 1/39      | 2/39          |
| brother      | 1    | 2        | 1/39      | 2/39          |
| ace          | 1    | 2        | 1/39      | 2/39          |
| test         | 1    | 2        | 1/39      | 2/39          |
| stay         | 1    | 2        | 1/39      | 2/39          |
| calm         | 1    | 2        | 1/39      | 2/39          |
| da           | 1    | 1        | 1/39      | 1/37          |
| peace        | 1    | 1        | 1/39      | 1/37          |
| quiz         | 1    | 1        | 1/39      | 1/37          |
so IITM unique words occurence = 13 + 26 = 39
Non IITM unique words occurence = 11 + 26 = 37

so for the given sentence
x = P(IITM/da, put, peace, thulp, quiz) = ($\frac{1}{39}$$\frac{3}{39}$$\frac{1}{39}$$\frac{2}{39}$$\frac{1}{39}$ ) $\frac{1}{2}$ = $\frac{1}{30074733}$ 
y =P(Non IITM/da, put, peace, thulp, quiz) = ($\frac{1}{37}$ $\frac{1}{37}$ $\frac{1}{37}$ $\frac{1}{37}$ $\frac{1}{37}$ )$\frac{1}{2}$ = $\frac{1}{138687914}$
so 13,86,87,914 > 3,00,47,433 == x > y
hence the sentence is of IITM Lingo
(i have used laplacian smoothing here without laplacian y = 0 so obv x > y)

#  3.5
{1}
>-Data Pre-processing is basically processing the data before feeding it to make it more useful for our machine learning models to work on. 
>- by using various methods (see below), we get useful data on which model can be trained effectively. 
>- for eg say there are some outliers in our data because of which our model got confused and trained accordingly, that could impact its accuracy since outlier could be just an exception or error
>
> PreProcessing is very Domain Specific, common steps used are-

- Filling up missing data (imputation):
>if our data is missing then 1) Libraries like scikit learn are incompatible ,2) if huge missing data its just not good
>
>techniques in imputation = 
>A. complete case analysis (CCA) :
>if some data is missing it will just remove the whole $x_i$  (column in our diagram)
>B. Frequent Category Imputation :
>you just fill the cell with the mode of the row (for our diagram)

 - Outliers Detection :
>-there are some box plot method z score methods, they included quartiles so i am skipping them since i havent read quartiles yet
 but in a nutshell, you can compute outliers

{2}
 > both are related to curse of dimensionality but both are different parts of feature engineering and both are not same, one is selecting only those features that affects the model more and other is including all the features and making new set of features that considering how much each features is affecting

curse of dimensionality : even if you increase the features, accuracy wont increase and your model will be computationally heavy 
reason is there will be less data now to fill the space


>in feature selection you determine the features that are affecting your output the most and keep those features only
>we do this to make model simpler and faster

> feature extraction : in this we transform original features into a new set of features that are more compact and informative like that in pca 



# PCA
this method basically reduces dimensions or fits our features into lower and more concentrated dimensions
it is a type of feature extraction method

first Linear Transformation - lets consider our basis vector (axis vector ) change from 
 $\left[ \begin{array}{ccc} 1 & 0 \\ 0 & 1 \end{array} \right]$ to $\left[ \begin{array}{ccc} 1 & 2 \\ -1 & 1 \end{array} \right]$  so this transformed our whole space so now any vector, v lets say at (2,3) shifted to    $\left[ \begin{array}{ccc} 1 & 2 \\ -1 & 1 \end{array} \right]$  $\left[ \begin{array}{ccc} 2\\ 3\end{array} \right]$ =  $\left[ \begin{array}{ccc} 8\\ 1\end{array} \right]$  , v = 2i + 3j shifted to 2(transfomed i) + 3(transformed j) == 2(i -j) +3(2i + j) = 8i + j

now lets see covariance matrix
variance just tell us how much data is spread around the mean in 1 dimension so xi - mean , take its square and average value would give is variance
covariance  tell us how much data is varied  in 2 dimensions together, it also tell us the relation between the 2 variables 
covariance matrix is simply $\left[ \begin{array}{ccc} var(x) & Cov(x,y) \\ Cov(x,y) & var(y) \end{array} \right]$  

Eigen Vectors and Values -
lets say we linearly transformed our basis vectors and as i said whole space will now transform and thus all vectors would change, but eigen vector dont they simply stretch or squish, so this are special kind of vectors, their values just tell us how much stretch or squish 

now lets say we have our data varied like this
![[Pasted image 20241022093647.png]]

so its intituitive that we need to project all this data into z line and treat z as our new and only feature
that means we need to linearly transform all the data such that it lies on z vector line
first we will find eigen vector from the covariance matrix, we treat covariance matrix as A and do the same things= A E = Lambda E
(A - Lambda I)Eigen Vector = 0
here we will calculate our eigen values, lambda and E

Standardisation also happens in this
theres something called bessels correction too 

note - treat our covariance matrix as transformation of basis vector this will change space such that when we look at space our data will be varied in new x and y axis
note - also we need to centre our data such that mean is at origin 

now this E will have 2 vectors Z and W, and their eigen values tells us how much data is spread across this vector, we'll choose the vector in which data is more varied and transform our dataset as 
Y = E X, where Y is the new dataset and X was the old dataset
hence we got our new feature Y at which training will be much better


see orthogonally diagonizable
![[Pasted image 20250130211403.png]]



doubt 1 - what does it mean to find eigen vector from covariance matrix
doubt 2 - how Y transforms by E X