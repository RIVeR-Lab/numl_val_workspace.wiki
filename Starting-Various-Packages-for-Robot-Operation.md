# How to Start All Necessary Packages and Scripts #
### This is by no means done yet, Jon is still putting it together ###
### This is sorta also functioning as my to-do list, so things marked with *//to-do* won't actually work yet

### When not specified, the command runs on Odin
$ ui_builder 
 > Run in it's own terminal on Odin.  For best operating practices, restart whenever smt_core restarts

ui_builder -> Be a Robot
 > This does different stuff the first time that it is clicked,just thought yall should know

link -> $ runControllerManager
 > This is only if you care about seeing the output of Controller Manager, otherwise run from ui_builder.  I highly recommend this, especially if you are running the forearms

ui_builder -> Logic Power On
 > This turns on logic power to the controller boards on the robot, it also starts reporting values to smt_core, so after this, add the joint states tab in ui_builder

Turn on and grab hold of the e-stop
 > If it's not on, then the next step won't work, if you don't have it, then there's other problems...

ui_builder -> Motor Power On
 > She should go purple, then blue, on her iron man chest light

ui_builder -> Init Rotor Motors
 > Velin suggests that you move her arms and legs a bit before running this, so that it's a bit less violent

Check for Faulted and Uninitialized Joints
 > Um, yeah, do this

link -> runIHMCController
 > You can do this in ui_builder, but running it on link will actually give you output.  This often takes up to 30 seconds to fully run, give it plenty of time

ui_builder -> Servo the Robot
 > According to Jordan, the optimal servo order is right arm, left arm, torso, head, right leg, left leg

link -> $ runROSNetworkProcessor
 > This starts alot of important stuff like pelvisHeightFixer *//to-do refactor this into numl_val_bringup* and numl_val_misc_rosjava_fixer

*//to-do figure out how to start pelvisHeightFixer and rosjava fixer if ROSNetworkProcessor fails.  Probably not common at all but...*

$ roslaunch numl_val_bringup robot_description.launch
 > This is important, but I'm not totally sure why, I should probably find out *//to-do*

$ roslaunch numl_val_bringup slider_board.launch *//to-do refactor and make launch file*
 > This will start the slider board and the video logging utility *//to-do refactor into numl_val_bringup*

link -> $ roslaunch numl_val_bringup mutisense.launch *//to-do check this*
 > Starts the multisense.  Use rqt_reconfigure to turn up the motor speed of the laser

$ roslaunch numl_val_bringup map_to_world.launch *//to-do make this launch file*
 > This publishes a map frame that is static relative to the stationary gantry, and *should* allow for a very 

link -> $ roslaunch numl_val_bringup forearm_control.launch *//to-do write this launch file*
 > This starts my ROS forearm controller.  Communicate with it either on the slider board or with the topic /arm_control.  ALSO, DO NOT IGNORE THE NEXT STEP.

link -> $ resetall *//to-do get a better name and maybe refactor into numl_val_bringup*
 > This essentially servos the hands.  They will NOT work without this.

slider board -> vCalibrate
 > Calibrates Valkyrie 'n stuff, may need to be run twice

slider board -> vStand
 > She stands up