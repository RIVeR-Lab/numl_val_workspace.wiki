# Safe Joint Limits
##### Quick Notes:
* These values might eventually change once we get better numbers, but they are the best *safe* values that have been compiled so far.
* For *values in italics* They do not necessarily represent the true min or max, but anything inside of those values is achievable.
* The direction of J2 and J4 is reversed on each arm.

### Left Arm:  
| |**High** | **Low** |  
| :----------- | :------: | ------------: |  
J1| 1.8 | -2.5  
J2| 1.2 | -1.4  
J3| 1.9 | -1.9  
J4| 0.0 | -2.1  
J5| *1.5* | *-1.5*  
J6| *0.3* | *-0.3*  
J7| *0.3* | *-0.3*  

### Right Arm:  
| |**High** | **Low** |  
| :----------- | :------: | ------------: |  
J1| 1.8 | -2.5  
J2| 1.4 | -1.2   
J3| 1.9 | -1.9  
J4| 2.1 | 0.0   
J5| *1.5* | *-1.5*  
J6| *0.3* | *-0.3*  
J7| *0.3* | *-0.3*  

### Left && Right Hand (they are the same):  
| |**High** | **Low** |  
| :----------- | :------: | ------------: |  
T Roll| *1.5* | 0.0  
T Prox| *3.0* | 0.3  
T Dist| *3.0* | 0.3  
Index| 3.0 | 0.3  
Middle| 3.0 | 0.3   
Pinky| 3.0 | 0.3  

### Head:  
| |**High** | **Low** |  
| :----------- | :------: | ------------: |  
J1| 1.1 | 0.0  
J2| 1.0 | -1.0  
J3| 0.0 | -0.8  

### Torso:
| |**High** | **Low** |  
| :----------- | :------: | ------------: |  
Yaw (Twist)| 0.9 | -0.9  
Pitch (Lean Forward)| 1.0 | *-0.4*  
Roll (Lean Sideways)| *0.37* | *-0.37*

This is relative to a stationary, simulation type world coordinate that faces straight forward. It's not exactly relative to pelvis either because the pelvis will move to help accommodate some torso positions. Best way to express joint limits on the real robot is that it's relative to the torso position the moment that you enter walking mode.

### Pelvis Height:  
| |**High** | **Low** |  
| :----------- | :------: | ------------: |  
For walking| *1.1* | *0.8*  
For standing| 1.2 | 0.5  

Walking is best at exactly 1, but is achievable in the given range. Standing at the upper/lower limits will cause the knees to quickly heat up and will force the robot to e-stop at some point, so it is best to not operation in ends of the limits for long periods of time.