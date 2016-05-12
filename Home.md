> This page needs editing on the content and format

> See the following references for guideline on using `Markdown` for editing Wiki's: 
> [Reference #1](https://guides.github.com/features/mastering-markdown/), 
> [Reference #2](https://help.github.com/articles/basic-writing-and-formatting-syntax/), and
> [Reference #3](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)

## Repository Guide

| Repo Name               | Description |
| ----------------------- | ----------- |
| `numl_val_workspace`    | Contains the wiki and vcs config files for managing the project      |
| `numl_val_bringup`      | Contains launch files for starting valkyrie and related programs     |
| `numl_val_demos`        | Smaller proof of concept and tech demo standalone programs           |
| `numl_val_mobility`     | All Code primarily for Valkyrie walking                              |
| `numl_val_manipulation` | All code primarily for Valkyrie manipulating the arms and grasping   |
| `numl_val_sensing`      | All code primarily for Valkyrie sensing, such as point cloud mapping |
| `numl_val_misc`         | Misc. stuff that while necessary, doesn't have a home in the other repositories, such as drivers |

## Getting started

### Install NASA valkyrie code
Go through full instructions located at [NASA-JSC-Robotics Wiki](https://github.com/NASA-JSC-Robotics/valkyrie/wiki/Setup-Valkyrie-Developer-Environment).

### Install IHMC software
Follow instructions at [IHMC_Workspaces Wiki](https://github.com/ihmcrobotics/ihmc_workspaces)

Append to your `.bashrc`:

```bash
source ~/ihmc_catkin_ws/install/setup.bash
```

### Check out our Code
```bash
mkdir -p numl_val_ws/src
cd numl_val_ws/src
catkin_init_workspace
git clone git@github.com:RIVeR-Lab/numl_val_workspace.git
cd numl_catkin_workspace
vcs import --input full_workstation.yaml ..
cd ../..
catkin_make
```

Then add the line to the end of your `.bashrc`, AFTER the `.bash_nasa_val` stuff:

```bash
source ~/numl_catkin_ws/devel/setup.bash
```

### Simulator
Gazebo is not yet supported, so you need to use IHMC's in house simulator called SCS.

Download Eclipse MARS for Java developers from the [eclipse download page](http://www.eclipse.org/downloads/packages/release/Mars/2).

```bash
git clone https://github.com/ihmcrobotics/ihmc-open-robotics-software
```

Open eclipse, file -> import -> gradle project -> select the ihmc-open-robotics-software folder as root directory, it should then import and build ~50 projects.

### Running SCS
You can either run SCS from eclipse, or you can run from a lunch file. 
To run from eclipse just run as
`ctr+shift+r -> ValkyrieROSAPISimulator.java`.

Note that it requires a `roscore` to be running in the background already, or you will not have rostopics.

To run from command line:

```bash
roslaunch ihmc_valkyrie_ros ihmc_valkyrie_scs.launch
```
