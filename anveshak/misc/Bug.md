
## Q 1) what is Bug Algorithm
https://medium.com/@sefakurtipek/robot-motion-planning-bug-algorithms-34cf5175ab39
https://maegantucker.com/projects/2018-04-01-me133b/ = good animations for tangent bug algorithm
https://www.cs.cmu.edu/~motionplanning/lecture/Chap2-Bug-Alg_howie.pdf
https://www.cs.bilkent.edu.tr/~culha/cs548/hw1/


this doesn't require a complete global map only the global goal position and its own position, orientation and can measure how much it travelled
effective when environment is unknown

 2 modes
- move in straight line
- follow a boundary
and it switches based on sensor data

4 types of bug algorithm
bug 0 1 and 2 = tactile sensing 
tangent bug = finite distance sensing
### Bug - 0
![[Pasted image 20250308154227.png]]
it works like this 
- move toward goal in straight line
- if object detected follow its boundary until a direct path is again found
- leave obstacle and continue

its incomplete because if if goal inside some object it wont terminate 
also it doesnt track best way to navigate = inefficient paths 
 
(assuming left turning robot)
![[Pasted image 20250308162136.png]]
for this example it fails
so we can add memory in it such that if it knows it came back to same point where it took left turn now take right turn instead of left

### Bug - 1
![[Pasted image 20250308154650.png]]
- goes toward goal in st line
- obstacle detected, encircle the obstacle and find best exit
complete algorithm because, finds the best path
but backtracks so less efficient
for proof of completeness check the pdf from cs.mu.edu


### Bug - 2 Algorithm
![[Pasted image 20250308155145.png]]
- goes toward goal in st line = m line
- detects obstacle, encircle it until it hits m line
- if point on m line is closer to goal continue towards goal 
- else continue encircling, if no shorter path found terminate
![[Pasted image 20250308162921.png]](bug 2 left, bug 1 right)
![[Pasted image 20250308163014.png]]
bug 1 = exhaustive search algorithm
bug 2 = greedy algorithm


### Tangent Bug Algorithm
![[Pasted image 20250308160115.png]]
here robot doesn't immediately follow object's boundary
these circles are range of sensors in robot
intiutive feel =
- move towards goal
- obstacle detected (from some distance)
- check if goal visible, move in direction that minimizes goal
- if goal blocked by obstacle, move along tangent until goal visible

after obstacle detection, it heads toward the point on obstacle that minimizes heuristic cost ( = distance b/w robot and point sensed on obstacle + distance b/w point sensed and goal)

![[Pasted image 20250308163903.png]]
at green dot, robot think it can go to goal until it reaches yellow where it detects obstacle o 1 o2, o3 and o4 
robot will see like this
![[Pasted image 20250308164031.png]]
condition is d(Oi, Qgoal) < d(X, qgoal)
x is current position
Heuristic is minimizing d(x, Oi) + d(Oi, qgoal)
so that is o1 or o2 now choose o1 or o2 that minimizes heuristic 
say o2 move towards that point, more points like this will be found do same
at some point herusitic will increase = switch to following boundary mode
so it reaches minima and then increases
