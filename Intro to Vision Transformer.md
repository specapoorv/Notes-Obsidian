transformer like architecture but instead of processing tokens like in llms 
in llms we use byte pair encoding etc to tokenise words word 2 vector embedding and so on
in vision transformer tokens are large image patches (small sections of images)
each patch is flattened and linearly projected into a vector 
like in image (3, 224, 224) split into 16 * 16 patches = 196 tokens (224/16 = 14 * 14 = 196 patches)

we know its just a sequence of words that transformer computes upon
since images are large like 224 squared this quickly becomes a problem
computing attention for this is very much impossible
so we can do localised attention and thats what cnn essentially do 
in cnn we put kernels and then attend them then another big layer which attends to thos so depth increases and in final layer we attend everything
![[Pasted image 20250406005343.png]]
in transformers we attend everytihng in a single layer by going over image patches

transformer in a way is a generalisation of a feed forward network
in feed forward network :
![[Pasted image 20250406005659.png]]
this highlighted nodes are attended based on wx + b equation but in transformer w isnt a fixed number its computed on fly and depends on what exact nodes are hence permutation invarient thats why we need positional encoding


- patch embedding 
	each patch is then unrolled and then multiplied with a vector E hence linearly transformed into a vector using learnable linear projection
![[Pasted image 20250406025951.png]]
we are basically doing this so that we can feed this into our encoder transformer correctly
but not yet we will also add a learnable embedding or the class token which idea come from BERT
in BERT we pre appended a special token CLS to every sentence and then obv it was embedded and then passed through several encoder layers 
so by this we are embedding the general representation of full sentence in a single token embedding and this is passed into the classification head
vision transfomer does the same 
![[Pasted image 20250406030626.png]]
it might not be that important in berts because it focuses on mass language modelling but in ViT  ideal mode of pre training is classification task


now we add positional encoding

then at the end its put into our standard transformer encoder from attention is all you need paper
![[Pasted image 20250406025443.png]]
so embedded patches into this thing 

also we take a special learnable embedding like class embedding 
![[Pasted image 20250406025319.png]]
