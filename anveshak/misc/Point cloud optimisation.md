pipeline : stereo camera -> depth map -> point cloud -> RTAB Map -> safe spot detection

depth map is an image with its pixel values proportional to the depth 
point cloud is calculated from this using camera intrinsics (focal length, principal point etc) so it gives us 3d coordinates in the camera frame
we can calculate the X Y Z by a formula basically that uses depth and camera intrinsics 
but this is *local point cloud*

RTAB Map for now consider it a slam system that also gives point cloud here it is stitched from many frames, world centric = *global point cloud* with loop closure and drift correction etc

so what we need to do is optimise the point cloud that RTAB uses at each key frame and stitches all this point clouds to make a full point cloud
or when it has formed a complete point cloud process it 



### Graph optimisation strategies 

firstly the odometry is the most important part of rtab map 
we are not using pixhawks odometry as of now so we are using visual odometry 
(pixhawk odometry might give better results/ more robust)

#### Visual Odometry

