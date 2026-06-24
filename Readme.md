i dont want to fucking do this 😭

#### Subscribers
- /state's data in form of Bool
- Zed2i's IMU data in form of IMU message
- enc_arm's data in form of  Float32Multi array
- /gps_coordinates's data in form of NavSatFix
- Zed2i's rgb image in form of Image message
- Zed2i's depth image in form of Image message

#### Publishers
- Int32MultiArray data on stm_write topic 
- WheelRpm data on /motion topic
- Int8 data on /gps_bool topic
- Int8 data on /rot topic

#### CV Bridge
for converting ros messages into images and constraining in the hsv ranges from [0, 150, 20] to [15, 255, 255]

#### Templates
taking left and right arrows images and applying gausian blur and then its taken as template for template matching 

#### Callbacks
##### Color Callback 
Subscriber = Zed2i's RGB 
converting ros image message to opencv image by suing bgr8 encoding method 
then crops the image by focusing on the centre and store in `self.color_image`
and makes the flag `self.got_image` = True 

##### Depth Callback 
Subscriber = Zed2i's depth 
converting ros image message to opencv image by using "passthrough" encoding method
then crops the image by focusing on the centre and stores in `self.depth_image`

##### gps callback 
Subscriber = gps_coordinates 
checks if msg.latitude and longitude is present or not if yes then :
stores them in `self.current_latitude` and `self.current_longitude` respectively 

##### Enc Callback
subscriber = enc_arm 
stores the 2nd array of the multi array data in `self.encoder_data`

##### Yaw callback 
takes imu's orientation data and converts the quarternion into euler data 
then takes the z value which is angle about z axis and stores it in `self.z_angle_in_rad` 

when data comes for the first time `self.initial_yaw` is measured by `self.z_angle_in_rad` and stored then for the next data we store the `self.z_angle_in_rad` in `self.z_angle`
by cleverly constraining the angles in $- \pi$ to $\pi$ 

#### Key Methods

1. **get_box**:
    
    - **Purpose**: Detects arrows in the color image using the YOLO model (best_cube.pt).
        
    - **Behavior**:
        
        - Runs YOLO prediction with a confidence threshold of 0.5 and a maximum of 2 detections.
            
        - Extracts bounding box coordinates (latest_xmin, latest_ymin, latest_xmax, latest_ymax).
            
        - Sets ret to True if an arrow is detected, False otherwise.
            
        - Displays the annotated image using OpenCV.
            
2. **cone_model**:
    
    - **Purpose**: Detects cones in the color image using the YOLO cone model.
        
    - **Behavior**:
        
        - Similar to get_box, but uses the cone model with a confidence threshold of 0.7.
            
        - Computes the depth at the center of the detected cone.
            
        - Returns ret, detection type ("Cone Detection"), arrow center, and depth.
            
3. **arrowdetectmorethan3**:
    
    - **Purpose**: Detects arrows when the distance is greater than 1.5 meters using the YOLO model.
        
    - **Behavior**:
        
        - Checks if color_image, depth_image, and results are available.
            
        - Computes the depth at the center of the detected arrow.
            
        - Validates the detection based on depth and bounding box position.
            
        - Returns ret, direction ("Not Available"), arrow center, and depth.
            
4. **arrowdetectlessthan3**:
    
    - **Purpose**: Detects arrows when the distance is less than 1.5 meters using template matching.
        
    - **Behavior**:
        
        - Applies Gaussian blur to the color image and converts it to grayscale.
            
        - Performs template matching for left and right arrow templates across multiple scales (0.03 to 0.3).
            
        - Selects the best match based on correlation coefficient (TM_CCOEFF_NORMED).
            
        - Draws a rectangle around the detected arrow if confidence exceeds 0.71.
            
        - Computes depth at the center of the detected arrow.
            
        - Returns ret, direction ("left" or "right"), arrow center, and depth.
            
5. **cone**:
    
    - **Purpose**: Detects cones using HSV color filtering and contour analysis.
        
    - **Behavior**:
        
        - Converts the image to HSV and applies a mask for orange/red colors.
            
        - Applies morphological operations and median blur to clean the mask.
            
        - Finds contours and computes convex hulls.
            
        - Filters hulls based on aspect ratio and area, ensuring they point upward.
            
        - Draws bounding rectangles around valid cones.
            
        - Returns a list of bounding rectangles.
            
6. **move_straight**:
    
    - **Purpose**: Controls the rover’s forward movement and GPS logging.
        
    - **Behavior**:
        
        - Publishes WheelRpm messages to control velocity and angular velocity.
            
        - Implements a proportional controller to adjust velocity based on distance to the target (circle_dist).
            
        - Stops the rover and triggers GPS logging when the distance is below circle_dist.
            
        - Logs GPS coordinates to coordinates.txt and sparsh2.csv after averaging 100 readings.
            
        - Initiates rotation (turn=True) after logging GPS data.
            
        - Handles competition completion by calling v1_competition.
            
7. **v1_competition**:
    
    - **Purpose**: Handles the end of the competition course.
        
    - **Behavior**:
        
        - Stops the rover and publishes zero velocity/omega.
            
        - Enters a loop checking for joystick mode (state=True).
            
        - Prints status messages until shutdown.
            
8. **process_dict**:
    
    - **Purpose**: Processes the angles_dict to determine the rotation angle after a search.
        
    - **Behavior**:
        
        - Finds the minimum distance key in angles_dict.
            
        - Computes the average encoder angle for the closest detected object.
            
        - Sets direction ("left" or "right") and rotate_angle based on the encoder angle.
            
        - Resets angles_dict and sets turn=True for rotation.
            
9. **rotate**:
    
    - **Purpose**: Rotates the rover to a target angle using IMU feedback.
        
    - **Behavior**:
        
        - Computes the yaw error (rotate_angle - abs(diff)).
            
        - Publishes WheelRpm messages with angular velocity (omega) based on the direction (dir).
            
        - Stops rotation when the error is within 0.5 * angle_thresh.
            
        - Updates initial_drift_angle and resets state variables.
            
10. **rot_in_place**:
    
    - **Purpose**: Performs in-place rotation when the distance is less than 1.5 meters.
        
    - **Behavior**:
        
        - Similar to rotate, but uses a different angular velocity (40 instead of 80).
            
        - Publishes rotation state (rot) to toggle steering mode.
            
        - Increments count_arrow after rotation.
            
        - Resets state variables.
            
11. **search**:
    
    - **Purpose**: Rotates the camera arm to search for arrows within a specified angle range.
        
    - **Behavior**:
        
        - Runs for 20 seconds (time_thresh) or until an arrow is detected.
            
        - Moves the camera arm to start_angle (50 degrees) and back, collecting encoder angles and distances.
            
        - Stores valid detections in angles_dict.
            
        - Resets the arm to the center and processes angles_dict when the search is complete.
            
12. **quaternion_to_euler**:
    
    - **Purpose**: Converts quaternion orientation to Euler angles (roll, pitch, yaw).
        
    - **Behavior**: Uses standard quaternion-to-Euler conversion formulas.
        
13. **main**:
    
    - **Purpose**: Orchestrates the main control logic based on the number of detected arrows (count_arrow).
        
    - **Behavior**:
        
        - If count_arrow < arrow_numbers:
            
            - Calls search if no arrow is detected (ret=False) or if in initialization mode (init=True).
                
            - Processes angles_dict if a search is completed.
                
            - Detects arrows using arrowdetectmorethan3 or arrowdetectlessthan3 based on distance.
                
            - Calls move_straight to navigate or rotate/rot_in_place to turn.
                
        - If count_arrow == arrow_numbers:
            
            - Detects cones using cone_model.
                
            - Calls move_straight or rotate based on the detection state.
                
14. **run**:
    
    - **Purpose**: Main loop for the node.
        
    - **Behavior**:
        
        - Runs at 10 Hz using rospy.Rate.
            
        - Calls get_box to detect arrows if image_avbl is True and count_arrow < arrow_numbers.
            
        - Calls main to execute the control logic.
            
        - Handles shutdown and closes OpenCV windows.
            

### Control Flow

The control flow of the zed_depth node is as follows:

1. **Initialization**:
    
    - The node initializes with rospy.init_node('zed_depth').
        
    - Publishers (motion, gps_bool, rot, stm_write) and subscribers are set up.
        
    - YOLO models and template images are loaded.
        
2. **Main Loop (**run**)**:
    
    - Runs at 10 Hz.
        
    - Checks if an image is available (image_avbl).
        
    - Calls get_box to detect arrows if fewer than arrow_numbers arrows have been detected.
        
    - Calls main to handle navigation logic.
        
3. **Main Logic (**main**)**:
    
    - **If** count_arrow < arrow_numbers:
        
        - If no arrow is detected or in search mode, calls search to rotate the camera arm.
            
        - Processes angles_dict to determine the rotation direction and angle.
            
        - Detects arrows using arrowdetectmorethan3 (distance > 1.5m) or arrowdetectlessthan3 (distance < 1.5m).
            
        - Calls move_straight to move forward or rotate/rot_in_place to turn based on the detected direction.
            
    - **If** count_arrow == arrow_numbers:
        
        - Detects cones using cone_model.
            
        - Moves straight or rotates based on cone detection.
            
        - Calls v1_competition when the course is complete.
            
4. **Search (**search**)**:
    
    - Rotates the camera arm to scan for arrows.
        
    - Collects encoder angles and distances in angles_dict.
        
    - Processes the dictionary to determine the rotation angle when the search is complete.
        
5. **Movement (**move_straight**,** rotate**,** rot_in_place**)**:
    
    - move_straight: Adjusts velocity based on distance to the target and logs GPS coordinates when close.
        
    - rotate: Rotates the rover to align with the detected arrow direction.
        
    - rot_in_place: Performs in-place rotation for closer arrows.
        
6. **Sensor Callbacks**:
    
    - Continuously update color_image, depth_image, z_angle, enc_data, current_latitude, and current_longitude based on incoming sensor data.
        
7. **Completion**:
    
    - When count_arrow reaches arrow_numbers, the node switches to cone detection or enters v1_competition to stop and wait for joystick mode.
