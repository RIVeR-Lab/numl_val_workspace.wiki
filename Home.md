## Repository Guide
numl_val_workspace    -> contains the wiki and vcs config files for managing the project

numl_val_bringup      -> contains launch files for starting valkyrie and related programs

numl_val_demos        -> Smaller proof of concept and tech demo standalone programs. 

numl_val_mobility     -> All Code primarily for Valkyrie walking

numl_val_manipulation -> All code primarily for Valkyrie manipulating the arms and grasping

numl_val_sensing      -> All code primarily for Valkyrie sensing, such as point cloud mapping

numl_val_misc         -> Misc. stuff that while necessary, doesn't have a home in the other repositories, such as drivers.


## Getting started

### Install NASA valkyrie code
Go through full instructions located at
https://github.com/NASA-JSC-Robotics/valkyrie/wiki/Setup-Valkyrie-Developer-Environment

### Install IHMC software
Follow instructions at
https://github.com/ihmcrobotics/ihmc_workspaces

Append to your .bashrc

source ~/ihmc_catkin_ws/install/setup.bash

### Check out our Code
mkdir -p numl_val_ws/src

cd numl_val_ws/src

catkin_init_workspace

git clone git@github.com:RIVeR-Lab/numl_val_workspace.git

cd numl_val_workspace

vcs import --input full_workstation.yaml ..

cd ../..

catkin_make

then add the line to the end of your .bashrc, AFTER the .bash_nasa_val stuff

source ~/numl_val_ws/devel/setup.bash