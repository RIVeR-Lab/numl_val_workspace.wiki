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

Okay with all of that in mind, follow the instructions located at [NASA-JSC-Robotics Wiki](https://github.com/NASA-JSC-Robotics/valkyrie/wiki/Setup-Valkyrie-Developer-Environment).

* Having problems? Make sure to check out the "Troubleshooting" section located [here](https://github.com/NASA-JSC-Robotics/valkyrie/wiki/Valkyrie-Source-Code) for common problems.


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

There are two ways to accomplish this, either running from the associated launch file (easiest) or by downloading and running from the source code in Eclipse.

## Running from Launch File

```bash
roslaunch ihmc_valkyrie_ros ihmc_valkyrie_scs.launch
```

## Running from Source Code

First you'll need to download Eclipse MARS for Java developers, which can be found [here](http://www.eclipse.org/downloads/packages/release/Mars/2).

Then download the source code:

```bash
git clone https://github.com/ihmcrobotics/ihmc-open-robotics-software
```

Next, open Eclipse, go to `file -> import -> gradle project`, and select the ihmc-open-robotics-software folder as the root directory, it should then import and build ~50 projects.

Then run `ValkyrieROSAPISimulator.java` from Eclipse.

* Note that it requires a `roscore` to already be running in the background before running the simulator. If you fail to do this, you will not have ROS topics.

# Running Code
If everything was installed and sourced properly, executing code can be accomplished using rosrun, i.e.
```bash
rosrun [package_name] [node_name]
```
To test everything out, try out one of the demos in the python_tutorials package, such as:
```bash
rosrun numl_val_demo_tutorials valkyrie_demo
```

***
Next, check out the [[Code Style Guide]] and the [[Repository and Code Organization]] before you start writing code!