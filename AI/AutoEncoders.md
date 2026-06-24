autoencoders are a type of unsupervised learnign method
model tries to represent very large data into most compact important features
![[Pasted image 20250720193105.png]]
encoder compresses the data into low representation which is held by bottleneck or latent space layer , finally the decoder reconstructs using the compressed representation to produce a data as similar to input data 

we can do this for images too 

so we can train this neural network but how do we measure the difference between output and input for say images
one method is compare each pixel and take average of these differences = **mean squared error** 
its just a matter of training a model at this point

but why we use such models its for dimensionality reduction
the number of neurons in bottleneck layer gives us the dimensions
if 2 neurons = 2 dimensions 
so we can plot how much the 2 neurons are activated and see that 
![[Pasted image 20250720193917.png]]
the data is organised and formed into clusters

a very important choice on how autoencoders work will be latent dimension = the number of neurons at the end of the bottleneck layer (basically the dimensions to represent that data) 

if the latent dimension is too low this will result in reconstruction to be poor 
but too much latent dimension means we are not really getting the compact representation

we can train autoencoders using recirculation too ![[bio inspired deep learning]]
### Undercomplete autoencoders
if latent dimension are less than input then = undercomplete autoencoders
this is the main use what we discussed before
The learning process is described simply as minimizing a loss function
$$L(x, g(f(x))),$$
x is input, f(x) is encoder function, h is encoded value(f(x) = h), g(x) is decoder function 

when encoder and decoder is linear(no activation function) and L = mean squared error then its equivalent to pca 
because 
![[Pasted image 20250720220311.png]]
but if we have non linear functions then it can learn more powerful non linear generalisation of pca 

but if autoencoder is given too many parameters it will learn to just copy the data and we wont get good enough low dimension space

### Regularised Autoencoders
now if we have latent space with higher capacity, then again it can copy the data without learning anything useful 

and if the capacity of encoder and decoder is too high then also this problem persists
> capacity : no. of layers and overall complexity of encoder layers it took to reach that latent layer 

so rather than limiting the capacity, regularised autoencoder use a *loss function with penalty* 

#### Sparse Autoencoders
![[Pasted image 20250730114245.png]]
h is again the latent layer/code layer
