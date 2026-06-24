 we know a line y = mx + c (a vector) converting it into pixel values to form line is called rasterisation 
 if m < 1 then we can sample x and get y values and if we have m > 1 then we can sample y and get x values 
 because y value will change in vector but pixels it will remain same for m < 1 

but we will have problem in which value is in between 2 pixels 
![[Pasted image 20250709160113.png]]
![[Pasted image 20250709160131.png]]
so y wont always increment but x will for m < 1 

so the idea is  
![[Pasted image 20250709160647.png]]
when the line is going through 2 pixels (its going through both 2,1 and 2,2 so problem is which one to choose)
we imagine its going between a gap between 2,1 and 2,2 

then find the nearest pixel to actual line 
so find d1 and d2 :
![[Pasted image 20250709160952.png]]

![[Pasted image 20250709161024.png]]
we calculate the actual y for the given x (=2) and fine d1 and d2 there and decide based on which one is smaller
