they took data at 250 Hz with 22 channels (given below) 
![[Pasted image 20250925204936.png | 400]]
i trained a model to detect if its left hand movement or not (binary classification) as a starting point since the electrodes we are going with was different then their setup and also finding reliabel grasp and release data was little tough

either way this model will be useful as we can remove misc info and then pass it to grasp and release mode
architecture i thought of using was EEGNET simply because its lightweight and since our dataset is also low (around 800 total examples) its good to have _less VC capacity_ model

more info : 
![[Pasted image 20250926173334.png]]
.gdf files have bytes like this on graph it will look like this
![[Pasted image 20250926173443.png]]
zoomin in it looks like this 
![[Pasted image 20250926173508.png]]
```
(reference :   
label_colors = {
276: 'lightgray', # Idling EEG (eyes open)
277: 'gray', # Idling EEG (eyes closed)
768: 'blue', # Start of a trial
769: 'green', # Cue onset left (class 1)
770: 'orange', # Cue onset right (class 2)
771: 'red', # Cue onset foot (class 3)
772: 'purple', # Cue onset tongue (class 4)
783: 'brown', # Cue unknown
1023: 'black', # Rejected trial
1072: 'yellow', # Eye movements
32766: 'cyan', # Start of a new run
})
```



this is just some more dataset images taken from another source but i couldnt find any annotations file so i had to skip it 

0 1 2 7 8 9 14 15 16
fc5 fc3 fc1 , c5, c3, c1, cp5, cp3, cp1
![[Pasted image 20250925211925.png]]
![[Pasted image 20250925212119.png]]

below graphs are for 1 cue related to motor imagery, either left hand or others =  right hand foot or tongue

this is RAW EEG data for all 22 channels (the label is given at top)
![[Pasted image 20250926170441.png]]
![[Pasted image 20250926170115.png]]
this graph is 
zp

others : 

![[Pasted image 20250926171338.png]]
![[Pasted image 20250926171446.png]]


![[Pasted image 20250926170147.png]]
this class imbalance problem in the dataset i tried to fix a little by doing some simple data augmentaion by slight shifts in signals, some small gaussian noise etc but there should be some minority represenation as thats what real dataset would also look like 
	

![[Pasted image 20250926172831.png]]
(graph looks a little weird maybe because of the color palette)



![[Pasted image 20250926184543.png]



![[Pasted image 20250926215246.png]]
![[Pasted image 20250926215300.png]]
![[Pasted image 20250927114911.png]]




![[Pasted image 20250926224438.png]]
![[Pasted image 20250926224457.png]]

![[Pasted image 20250927114932.png]]





kaggle dataset

![[Pasted image 20250927110633.png]]

- **HandStart:** The hand begins moving toward the object.
- **FirstDigitTouch:** The first finger (digit) makes contact with the object.
- **BothStartLoadPhase:** Both fingers start applying load to the object, preparing for a lift.
- **LiftOff:** The object leaves the table as the upward force exceeds its weight.
- **Replace:** The object is placed back onto the table surface.
- **BothReleased:** Both fingers release the object after placement.

- **Rich Multimodal Recordings:** The dataset provides synchronized EEG for brain activity, EMG for muscle activity, and mechanical signals like grip/load force and object movement. This comprehensive signal ensemble enables end-to-end modeling of both the planning and execution stages of grasping and releasing actions.
    
- **Systematic Event Annotation:** Every trial is marked with six well-defined behavioral events, allowing supervised training for temporal event detection and phase segmentation tasks. These annotations are standardized across all subjects and trials, facilitating reliable model learning.
    
- **Variation in Task Difficulty:** By varying object weights and friction, the dataset naturally captures a range of motor adaptation strategies. This diversity helps machine learning models generalize to different physical situations, improving robustness in real-world grasp and release scenarios.
    
- **Large Sample Size and Task Consistency:** With over 3,900 trials and consistent experimental protocols, the dataset has sufficient statistical power for training deep learning and sequence modeling techniques, while minimizing overfitting risks.
    
- **Clear Train/Test Split:** The design provides labeled training data and fully withheld test data, supporting valid performance evaluation for models aiming to automate event detection purely from sensor signals. 

![[Pasted image 20250927114015.png]]
slight variation is visible 
