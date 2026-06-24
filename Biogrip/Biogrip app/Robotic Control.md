https://www.numberanalytics.com/blog/power-emg-motor-control-learning
 (ISSN: 2637-4579) Comprehensive Study on EMG Feature Extraction and Classifiers

here using EMG data will significantly enhance the smoothness, we used EMG for classification before too
the processed emg signal can be analyzed in time domain for examining the amplitude and timing and in frequency domain for examining the power spectral density of signal
now the relation b/w emg and muscle force is complex, dependent on multiple factors 
but at a simpler level we can say 
$$F = a (EMG)^b$$
a and b depends on muscle and task being performed

we need to get some features from EMG 
### feature extraction from EMG
features taken from time domain are more common because they are easy and quick to calculate 
we take these features like:
- IEMG : area under the emg curve![[Pasted image 20250621193842.png]] 
- MAV : ![[Pasted image 20250621193856.png]] its used for detecting and gaugin contraction levels
- MAVS : just slope of MAV _MAVSi= MAVi+l - MAV_
- SSI : ![[Pasted image 20250621194040.png]]  expresses the energy oof EMG signal
- RMS : ![[Pasted image 20250621194156.png]]  in the above formula we put RMS usually

and there are bunch of more such features in frequency domain like Autoregressive coefficients, frequency Median, Power spectral density etc these are used to calculate muscle fatigue etc

then we use classifiers like NN, SVM, LDA etc they help us estimate the motor unit force fatigue etc

## static pose estimation
here we have n number of poses already defined like grasp, extend arm, rotate wrist etc
we get the intent from EEG and EMG gives us the actual muscle activation data like biceps are being activated with that we also get muscle force etc
now we fuse this 2 data and finally get the target joint angle 

now we can simply put this into pid controller so our arm's joint motors spins correctly and arm reaches the target joint angle effectively from the current joint angle (system will store this data)

now say our emg data says the force is only 0.4 of the defined force then we move slowly or stop earlier 

## grasping a cup kind of task
i think this will be very hard to find from EEG so we will need a camera to get the coordinates of cup then just a command from brain to move the arm to grab that
emg data will confirm and give us data how fast to move the arm 
then we will just put this coordinates into inverse kinematics to get joint angle and then again PID for smoother control

## Continuous pose estimation
(A review on EMG-based motor intention prediction of continuous human upper limb motion for human-robot collaboration Luzheng Bi et al.)

this is the hardest but the most exciting one,

now EMG signals are directly related to force as i said above, as a result 2 approaches are there
1. estimate acceleration from force/torque and that is used to predict joint angle/position
2. other aproach is emg signal is directly mapped to joint angle by using some model (like NN)

once we get joint angle we can employ all sorts of control logic to get smoother control like PID control, Kalman Filtering,trajectory smoothing etc 
##### PID
we must have the current speed v and the expected speed vi
we will calculate the error of both 
e = vi - v
more the error increase it more 
if negative it will decrease more

u = kp e (only taking proportional)
![[Pasted image 20250313204145.png]]
we will the apply pwm value as u to decrease error
more the kp it will overshoot and undershoot

we can add integral 
ki integration (edt)
to remove steady state error
if the error becomes sufficiently small control effect reduces hence steady state
integral sums up error of previous whole time and add that

derivative term
predicts the future error trend and add a damping effect to prevent overshooting
system may overshoot and osciallate z

##### Inverse Kinematics

![[photo_6255809502771266944_y.jpg | 200]]![[photo_6255809502771266945_y (1).jpg | 200]]  ![[photo_6255809502771266947_y.jpg | 200]]
![[photo_6255809502771266948_y.jpg|200]] ![[photo_6255809502771266949_y.jpg|200]]
https://matlabsimulation.com/robotic-arm-simulation-python/

code with output = 
https://drive.google.com/drive/folders/1FLZJe-uxZv0JNp99qvTVoCOO8Gkn36Xl?usp=sharing

## Low Latency and High accuracy
- for low latency we will need our models to be light and reduce computations 
- for whatever method we use we will have to get a balance between heavyness and impact,
- we also need to reduce the communication lag for that we need to employ fast communication protocols like SPI or CAN
- although CAN is not fast but the data we are sending must be correct so a little bit of lag for error prone system is better choice, hence using UART might be not the best option








