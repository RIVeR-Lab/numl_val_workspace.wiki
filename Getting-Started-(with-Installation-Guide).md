So you want to get started with Valkyrie? Well great! The following will guide you through the install of all the necessary code, how to run the Valkyrie simulator, and finally how to execute one of the sample codes.

# Installation
## Pre-requisites
(This guide assumes you are running Ubuntu 14.04)

You must have ROS Indigo installed (if you don't, the installation guide can be found [here](http://wiki.ros.org/indigo/Installation/Ubuntu)).

## Install NASA Valkyrie Code


### 1. Pull Debians from ROS and Gazebo
```bash
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
sudo apt-key adv --keyserver hkp://pool.sks-keyservers.net --recv-key 0xB01FA116

sudo sh -c 'echo "deb http://packages.osrfoundation.org/gazebo/ubuntu `lsb_release -cs` main" > /etc/apt/sources.list.d/gazebo-latest.list'
wget -O - http://packages.osrfoundation.org/gazebo.key | sudo apt-key add -
```

### 2. Pull NASA Debians
Instructions found [here](https://github.com/RIVeR-Lab/numl_val_admin/blob/master/wiki%20page%20passwords/bintray.md).

### 3. Generate and/or Add SSH keys to the RIVeR Gitlab account
If you already have a Gitlab account that has access to the NASA code then just ensure that you have an SSH key in order to download the NASA repositories.

If you do not have a Gitlab account, then use the RIVeR Gitlab account (ask a Valkyrie lead for the account information).

Instructions for generating and/or adding an SSH key can be found [here](https://gitlab.com/help/ssh/README).

### 4. Install Valkyrie Software
Follow the guide located at [NASA-JSC-Robotics Wiki](https://gitlab.com/nasa-jsc-robotics/valkyrie/wikis/install-developer-computer).
* Note: Make sure to follow the instructions for "NEU Unit C"


### Troubleshooting
* **VCS Import** - Some have experienced issues with VCS import not fully working (i.e. VCS import hangs and never completes). If this occurs, <kbd>Ctrl</kbd>+<kbd>C</kbd> the command and you will have to individually pull the required repositories (i.e. any folder that is empty in `~/val_indigo/src` will need to be git cloned from it's respective repository on Gitlab).

* **Libcheese and Unity Control Error**- Just run this to fix `sudo apt-get install  libglew-dev libcheese7 libcheese-gtk23 libclutter-gst-2.0-0 libcogl15 libclutter-gtk-1.0-0 libclutter-1.0-0  xserver-xorg-input-all`

* **rosdep Fail** - If the `rosdep install --from-paths src -i -y` command fails on the gazebo packages just go ahead and pull the following packages on your own `sudo apt-get install libgazebo7 libgazebo7-dev gazebo7-common gazebo7-plugin-base`


## Install IHMC Software
Make sure you have an SSH key for your computer associated with your Github account. Directions for this can be found [here](https://help.github.com/articles/generating-an-ssh-key/).

### Pull Down the Valkyrie Developer Workspace
```bash
git clone https://github.com/ihmcrobotics/ihmc_workspaces.git
mkdir ihmc_catkin_ws
cd ihmc_catkin_ws
catkin config --init --mkdirs --install --cmake-args -DCMAKE_BUILD_TYPE=Release
catkin config --extend ~/val_ws/install
cd src
vcs import < "$HOME"/ihmc_workspaces/catkin_workspaces/ihmc_valkyrie_developer_workspace.yaml
cd ..
rosdep update
rosdep install --from-paths src -i -y
catkin build -s
source ~/.bashrc
```

### Source the IHMC Workspace

In the `~/.val_extras.d/` directory, create a new file named `20_ihmc_ws` and add the following contents.

Contents of the `~/.val_extras.d/20_ihmc_ws` file:
```bash
#!/bin/bash

# This workspace example is specific to a configuration with IHMC code.
# Copy this file to the ~/.val_extras.d/ directory.
# Please read ~/.val_extras.d/README.md for additional instructions.
# This example assumes the empty SOURCE_EXTRAS file has been added to ~/.val_extras.d/SOURCE_EXTRAS.
# This example assumes any desired workspace underlays have been created in the catkin_tools config.
# This example assumes users are using the ros install space (no devel, no isolated).
# Additional IHMC parameters can be found in the ~/.ihmc directory.

# Java home export
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64/

# Set the workspace path variable here
export VAL_EXTRAS_WS=~/ihmc_catkin_ws

# Source the VAL_EXTRAS_WS install workspace if it exists
if [ -f $VAL_EXTRAS_WS/install/setup.bash ]; then
  echo "Workspace: $VAL_EXTRAS_WS/install/setup.bash"
  source $VAL_EXTRAS_WS/install/setup.bash
else
  # Source the $VAL_EXTRAS_WS src workspace otherwise
  if [ -d $VAL_EXTRAS_WS/src ]; then
    echo "Workspace: $VAL_EXTRAS_WS/src"
    export ROS_PACKAGE_PATH=$VAL_EXTRAS_WS/src:$ROS_PACKAGE_PATH
  fi
fi
```

Next, add an empty file the `.val_extras.d` directory named `SOURCE_EXTRAS`.


## Install NUML (Northeastern/UMass Lowell) Code

Follow the instructions at [NUML_Val_Workspace README](https://github.com/RIVeR-Lab/numl_val_workspace).

Then, in the `~/.val_extras.d/` directory, create a new file named `numl_ws` and add the following contents.

Contents of the `~/.val_extras.d/numl_ws` file:
```bash
#!/bin/bash

# This workspace example is a generic third-party configuration.
# Copy this file to the ~/.val_extras.d/ directory.
# Please read ~/.val_extras.d/README.md for additional instructions.
# This example assumes the empty SOURCE_EXTRAS file has been added to ~/.val_extras.d/SOURCE_EXTRAS.
# This example assumes any desired workspace underlays have been created in the catkin_tools config.
# This example assumes users are using the ros install space (no devel, no isolated).

# Set the workspace path variable here
export VAL_EXTRAS_WS=~/numl_catkin_ws

# Source the VAL_EXTRAS_WS install workspace if it exists
if [ -f $VAL_EXTRAS_WS/install/setup.bash ]; then
  echo "Workspace: $VAL_EXTRAS_WS/install/setup.bash"
  source $VAL_EXTRAS_WS/install/setup.bash
else
  # Source the $VAL_EXTRAS_WS src workspace otherwise
  if [ -d $VAL_EXTRAS_WS/src ]; then
    echo "Workspace: $VAL_EXTRAS_WS/src"
    export ROS_PACKAGE_PATH=$VAL_EXTRAS_WS/src:$ROS_PACKAGE_PATH
  fi
fi

```


***


# Running the Simulator
To simulate Valkyrie, you can either run from IHMC's in house simulator called SCS, or Gazebo.

## Gazebo
> Experimental still, try at your own risk...

First, download the Valkyrie Controller
```bash
wget -P $HOME/Downloads https://osrf-distributions.s3.amazonaws.com/srcsim/valkyrie_controller.0.8.2.tar.gz
tar -xvf $HOME/Downloads/valkyrie_controller.tar.gz -C $HOME
```

If you do not already have the a `IHMCNetworkParameters.ini` file (located in `$HOME/.ihmc`) then download the file from here
```bash
curl https://raw.githubusercontent.com/ihmcrobotics/ihmc_ros_core/0.8.0/ihmc_ros_common/configurations/IHMCNetworkParametersTemplate.ini > ${HOME}/.ihmc/IHMCNetworkParameters.ini
```

Add IS_GAZEBO variable to your `.bashrc`
```bash
echo 'export IS_GAZEBO=true' >> ~/.bashrc
```
And finally, to run Valkyrie in Gazebo
```bash
roslaunch numl_val_misc_gazebo valkyrie_gazebo.launch
```

> To get the LiDAR working...(hopefully a temporary additional step...also, it could potential break other things...)
Navigate to the ihmc_ros_common package and in the `robot_description_common.launch` change the file to have the following contents:

```bash
<launch>
  <arg name="robot_name" default="" />
  <arg name="model_file" default="" />

  <param name="/$(arg robot_name)/robot_description" textfile="$(arg model_file)" />
  
  <param name="/ihmc_ros/robot_name" value="$(arg robot_name)" />

  <node name="joint_state_publisher" pkg="joint_state_publisher" type="joint_state_publisher">
    <param name="use_gui" value="FALSE"/>
    <rosparam param="/source_list">[/multisense/joint_states, /hardware_joint_states]</rosparam>
  </node>

  <node name="robot_state_publisher" pkg="robot_state_publisher" type="robot_state_publisher" >
    <!-- remap from="joint_states" to="/ihmc_ros/$(arg robot_name)/output/joint_states" / -->
    <remap from="robot_description" to="/$(arg robot_name)/robot_description" />
  </node>
</launch>
```
> Note that you'll need joint_state_publisher installed as well...`sudo apt-get install ros-indigo-joint-state-publisher`

## SCS
To run SCS you can either use the binaries (easiest) or source code.

### From Binaries
```bash
roslaunch ihmc_valkyrie_ros ihmc_valkyrie_scs.launch
```

### From Source Code

First you must download the source code, then you can either run from a roslaunch file or using Eclipse.

You must also have OpenJDK 8 installed, instruction can be found [here](http://ubuntuhandbook.org/index.php/2015/01/install-openjdk-8-ubuntu-14-04-12-04-lts/).

#### Download Source Code
Create an Eclipse workspace directory and then download the source code:
```bash
cd
mkdir ihmc_eclipse_ws
cd ihmc_eclipse_ws
git clone https://github.com/ihmcrobotics/ihmc-open-robotics-software
```

#### Running Source Code from Launch File

First, edit the launch file to run from the SCS source code.  
Navigate to `~/ihmc_catkin_ws/src/ihmc_valkyrie_ros/launch` and open up the file `ihmc_valkyrie_scs.launch`  
Inside the file change the default value of the "use_local_build" to true (i.e. the line should read `<arg name="use_local_build" default="true" />`)

Finally, to run the simulator:
```bash
roslaunch ihmc_valkyrie_ros ihmc_valkyrie_scs.launch
```

#### Running Source Code from Eclipse

To run the code from source, you'll need the Eclipse IDE for Java developers (many have been successfully running with Mars 2, but newer versions should work as well. Older version however, will not work). The Mars 2 release can be found [here](http://www.eclipse.org/downloads/packages/release/Mars/2).

Next, open Eclipse and when prompted, set the `ihmc_eclipse_ws` as your workspace.
Then go to `file -> import -> gradle -> gradle project`. The gradle wizard should appear and click through until you are asked for 'Project root directory', which you should set to the `ihmc-open-robotics-software` folder. Finish the wizard and it should then import and build ~50 projects.

Next, run `NetworkParametersCreator.java` from Eclipse. You do not need to change any of the parameters just click save.

* Note: To find the java file simply hold down <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>R</kbd> to pop up a search window.

Finally, to get SCS running simply run `ValkyrieROSAPISimulator.java` from Eclipse.

* Note: This requires a `roscore` to already be running in the background before starting the simulator. If you fail to do this, you will not have ROS topics.


***


# Running Code
If everything was installed and sourced properly, executing code can be accomplished using rosrun, i.e.
```bash
rosrun [package_name] [node_name]
```
To test everything out, try out one of the demos in the python_tutorials package, such as:
```bash
rosrun numl_val_demo_tutorials zero_arms
```

***
Next, check out the [[Code Style Guide]] and the [[Repository and Code Organization]] before you start writing code!