VERSION = 1.2
optimisation left and lot of variables could be redundant 

## general
entire pointcloud is divide into 200* 200 grid and the scale factor is 10 which means 1 meter in real life equivalent to 10 points(units) in map 
- `corner coordinates `: the coordinates of the top left corner (extracted using another code during runtime) 
-  `arena width & arena height` = (10, 8) : this is used to limit the points within the arena 
- `kernel size (7)` : this is used as sliding window for safe points detection 

## Safe points and obstacle points
- `Slope Threshold = 0.15` : it calculates the maximum slope of the center point of the kernel with the other points in tht kernel and returns the maximum slope, if that slope crosses threshold then the centre of kernel = obstacle 
- `z_height threshold` = 0.1 : if the z value of the point is greater than the threshold then it is obstacle 
- `dz_map[i, j]` = 0.5 : it calculates the difference between the highest and lowest point int the kernel, if it exceeds 0.5 then obstacle

## Custom Clustering
first a sliding window of square kernel (`size = 15 and sepp_size/stride = 5`) is passed over the arena and no. of safe points and obstacel points are calculated and confidence = ratio of these 2 is calculated 

- `points_threshold` = 50 : its the threshold for number of safe spots in the square kernel 
- `confidence` = 0.95 : 
- `unsafe_threshold` = 0 : its the threshold for number of unsafe spots in square kernel
- `z_hei` = 0.1 : its the threshold of the z value , if cluster if above this it wont be considered (redundant for now, will remove later)

we get a list of cluster from this mapped with its confidence in a dict
then we go to each centroid and in the `radius of 1.2` meter we count the number of centroids around it, if its >` count_threshold(= 10)` then we append it in self.indexes
basically if its appended then it wont be selected

now we again go to each centroid and in `1.5 meter radius` and delete the centroid by comapring their confidence 
if confidence = 1 then for now choose it randomly but we tried with `surrounding region score` (it had no greater effect) 

[update] : now if confidence is same then instead of removing it, we take average (through avg_centroid function) of all those centroids in the radius  = 1.75
this radius is 1.75 because -> [insert image here]

## Flow of code

### Safe Points
### Clustering
#### Process safe spots
`safe_np` -> an np array of real world safe spots

`safe_grid_x/y` -> converts the (safe_np array) real world safe point coordinates to grid safe point coordinates and stores it

`grid_x/y` -> saves the corner coordinates in grid coordinate system
`grid__x/y` -> this is to get the other 2 corner coordinates basically for arena boundary

now a `mask` is formed for containing the points in the sliding kernel for both safe and unsafe points and counting their numbers

now if the
number of safe_points in the kernel >= threshold(`POINTS_THRESHOLD`) and number of unsafe points <= threshold(`UN_THRESHOLD`) -> centroid of all the safe point is considered cluster

and for that centroid its `confidence` is calculated which is the ratio of safe/unsafe points
if there is no unsafe points, an arbritarly higher confidence is given instead (100000)
(a check of confidence > 0.95 is also there)

next a `height check` exists which measures the centroids height and if its > threshold(`z_hei`) it wont be considered

after all these checks the valid centroids are put into a `list of dictionaries` : `self.list_centroid_conf` in which each dictionary has these values
```python
dict = {
	"centroid" : value
	"confidence" : value
	"distance" : distance from home point
}
```

now `best_centroid()` is called 

#### best_centroid
this function gives the cascading effect and eliminates centroids based on the confidence value with the radius = 1.5 
[insert image here]

it starts from the first element of the list of dictionaries,which is determined by how the kernel slides
right now it starts from top left and goes right then down and goes right...

now saw we are on first centroid = top left one
it makes a 1.5m radius around it (max 24 centroids) and checks with all those centroids if their confidence is greater, if its higher , current centroid is removed 

this happens till last centroid

cascading : 



