So you want to get started with Valkyrie? Well great! The following will guide you through the install of all the necessary code, how to run the Valkyrie simulator, and finally how to execute one of the sample codes.

# Installation
## Pre-requisites 
You must have ROS Indigo installed (if you don't, the installation guide can be found [here](http://wiki.ros.org/indigo/Installation/Ubuntu)).

Also, this guide assumes you are running Ubuntu 14.04.

## Install NASA Valkyrie Code

Before installing NASA's Valkyrie code, please note that you **DO NOT** need to install anything in the "NASA Debians" section so skip over it. You also **DO NOT** need to add the Vanguard user so you can skip the following commands located in the "Setup and User Groups" section:
```bash
sudo adduser vanguard
sudo usermod -a -G sudo vanguard
sudo usermod -a -G ros vanguard
```

Also, when you get to the "Download Code" section, you are going to want the "Developer or Testbed Workspace".

Okay with all of that in mind, follow Step 1 and Step 2 of the instructions located at [NASA-JSC-Robotics Wiki](https://gitlab.com/nasa-jsc-robotics/valkyrie/wikis/Get-Valkyrie-Code).

* Having problems? Make sure to check out the "Troubleshooting" section located [here](https://gitlab.com/nasa-jsc-robotics/valkyrie/wikis/Valkyrie-Source-Code) for common problems.


## Install IHMC Software
Follow the instructions at [IHMC_Workspaces README](https://github.com/ihmcrobotics/ihmc_workspaces)

Add to the end of your `.bashrc` **AFTER** the `.bash_nasa_val` stuff:

```bash
source ~/ihmc_catkin_ws/install/setup.bash
```


## Install NUML (Northeastern/UMass Lowell) Code
Follow the instructions at [NUML_Val_Workspace README](https://github.com/RIVeR-Lab/numl_val_workspace)

Add to the end of your `.bashrc` **AFTER** the `.bash_nasa_val` stuff and `source ~/ihmc_catkin_ws/install/setup.bash`:

```bash
source ~/numl_catkin_ws/devel/setup.bash
```

# Running the Simulator
Gazebo is not yet supported, so you will need to use IHMC's in-house simulator called SCS.

There are two ways to accomplish this, either running from the associated launch file or by running from the source code in Eclipse. Currently, for either method, you must first download the source code before being able to run the simulator with the current API.

## Downloading the Source Code

Create an Eclipse workspace directory and then download the source code:
```bash
$ cd
$ mkdir ihmc_eclipse_ws
$ cd ihmc_eclipse_ws
$ git clone https://github.com/ihmcrobotics/ihmc-open-robotics-software
```


## Running from Launch File

Due to the new API change, before running from a launch file, you must change the launch file to run from the SCS source code.  
Navigate to `~/ihmc_catkin_ws/src/ihmc_valkyrie_ros/launch` and open up the file `ihmc_valkyrie_scs.launch`  
Inside the file change the default value of the "use_local_build" to true (i.e. the line should read `<arg name="use_local_build" default="true" />`)

Then export the ihmc source location in your .bashrc:
```bash
$ echo 'export IHMC_SOURCE_LOCATION=~/ihmc_eclipse_ws/ihmc-open-robotics-software/' >> ~/.bashrc
```

Next, make the ihmc catkin workspace
```bash
$ cd ihmc_catkin_ws
$ catkin_make install
```

Finally, to run the simulator:
```bash
$ roslaunch ihmc_valkyrie_ros ihmc_valkyrie_scs.launch
```

## Running from Source Code

To run the code from source, you'll need the Eclipse IDE for Java developers (many have been successfully running with Mars 2, but newer versions should work as well. Older version however, will not work). The Mars 2 release can be found [here](http://www.eclipse.org/downloads/packages/release/Mars/2) though.

Next, open Eclipse and when prompted, set the `ihmc_eclipse_ws` as your workspace.
Then go to `file -> import -> gradle -> gradle project`. The gradle wizard should appear and click through until you are asked for 'Project root directory', which you should set to the `ihmc-open-robotics-software` folder. Finish the wizard and it should then import and build ~50 projects.

Next, run `NetworkParametersCreator.java` from Eclipse. You do not need to change any of the parameters just click save.

* Note: To find the java file simply hold down the `ctrl` + `shift` + `r` keys to pop up a search window.

Finally, to get SCS running simply run `ValkyrieROSAPISimulator.java` from Eclipse.

* Note: This requires a `roscore` to already be running in the background before starting the simulator. If you fail to do this, you will not have ROS topics.

# Running Code
If everything was installed and sourced properly, executing code can be accomplished using rosrun, i.e.
```bash
$ rosrun [package_name] [node_name]
```
To test everything out, try out one of the demos in the python_tutorials package, such as:
```bash
$ rosrun numl_val_demo_tutorials zero_arms
```

***
Next, check out the [[Code Style Guide]] and the [[Repository and Code Organization]] before you start writing code!