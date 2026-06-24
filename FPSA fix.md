pwm_msg in steer is constrained within [-127, 127]

pwm_msg in steering [case 1] is controlled by axes 3 (right button up down axis) but its also constrained in -127 to 127 
because its multiplying with seld.s_arr and all its values are 127
in [case 2] pwm_msg is constrained to - 127 to 127 only and controlled by steer op_dir axis 
in [cas 3] also same thing controlled by full_potential_pwm which is fl fr bl br axis

pwm_msg in drive 
in rot in place its constrained by
drive_multipliers max = 180, min = 35 and then axis multiplies from 0 to 1 

error most probably here
if not rot_in_place and when in mode 3 = 140 speed then after averaging it adds avg_vel + avg_omega 
