##Safe Joint Limits
#####Quick Notes:
These values might eventually change once we get better numbers, but they are the best *safe* values that I have compiled so far
<br/>
<br/>
For *values in italics* I'm not sure if they represent the true min or max, but anything inside of those values is for sure safe
<br/>
<br/>
The direction of J2 and J4 is reversed on each arm
<br/>
<br/>

###Left Arm:  
| |**High** | **Low** |  
| :----------- | :------: | ------------: |  
J1| 1.8 | -2.5  
J2| 1.2 | -1.4  
J3| 1.9 | -1.9  
J4| 0.0 | -2.1  
J5| *1.5* | *-1.5*  
J6| *0.3* | *-0.3*  
J7| *0.3* | *-0.3*  

###Right Arm:  
| |**High** | **Low** |  
| :----------- | :------: | ------------: |  
J1| 1.8 | -2.5  
J2| 1.4 | -1.2   
J3| 1.9 | -1.9  
J4| 2.1 | 0.0   
J5| *1.5* | *-1.5*  
J6| *0.3* | *-0.3*  
J7| *0.3* | *-0.3*  

###Left && Right Hand (They're the same):  
| |**High** | **Low** |  
| :----------- | :------: | ------------: |  
T Roll| *1.5* | 0.0  
T Prox| *3.0* | 0.3  
T Dist| *3.0* | 0.3  
Index| 3.0 | 0.3  
Middle| 3.0 | 0.3   
Pinky| 3.0 | 0.3  

###Head:  
| |**High** | **Low** |  
| :----------- | :------: | ------------: |  
J1| 1.1 | 0.0  
J2| 1.0 | -1.0  
J3| 0.0 | -0.8  

###Torso:
| |**High** | **Low** |  
| :----------- | :------: | ------------: |  
Yaw (Twist)| 0.9 | -0.9  
Pitch (Lean Forward)| 1.0 | *-0.4*  
Roll (Lean Sideways| *0.37* | *-0.37*  
This is relative to a stationary, simulation type world coordinate that faces straight forward.  It's not exactly relative to pelvis either because pelvis will move to help accommodate some torso positions.  I'm still not totally sure the best way to express joint limits on real robot other than saying that it's relative to the torso position the moment that you enter walking mode.

###Pelvis Height:  
| |**High** | **Low** |  
| :----------- | :------: | ------------: |  
Really Safe| *1.1* | *0.8*  
You're probably fine| 1.2 | 0.5  

Note, these aren't exactly ** safe **, infact, there's a decent chance of her falling over at a height of .5, but not necessarily, so that's up to you.  For super safe limits, use a high of 1.1 and a low of .8.  Walking is good at exactly 1.  Also, make sure that you use the /control/pelvis_height_trajectory_adjusted_world topic. 