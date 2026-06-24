it distriubutes the elements of array into some number of buckets and then sorting each bucket individually

either by different sorting algo or by recursively doing bucket sort
![[Pasted image 20260220220454.png]]

so it works best when input is uniformly distributed

first we create n empty buckets
`vector<vector<float>> buckets(n);`

then we just sort each bucket using Insertion sort of std::sort 


