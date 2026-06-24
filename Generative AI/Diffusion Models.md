# DDNP (denoising diffusion probabilistic models)
key idea is to 
![[Pasted image 20260319212620.png]]
noise the image step by step, until it reaches a very noisy image and then train a model such that it can regenerate an image like this from pure noisy image 

mathematically the paper formulates like this
lets say we sample a point from our distribution (say our data is of images of natural images) lets call it x0

now we add a beta noise (drawn from gaussian distribution) to x0

x1 = x0 + beta

we can say this is simply drawing from a gaussian distirbution that is centered at x0 and variance beta
(because beta is N(0, variance) ![[Pasted image 20260319213551.png]]) 

then we add to x2
x2 = x1 + beta = x0 + 2beta

so this is simply variance has become twice beta

if we do it t times 
![[Pasted image 20260319213908.png]]

now variance has become infinite kinda -> variance exploding diffusion 