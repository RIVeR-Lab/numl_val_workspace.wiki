# System Requirements

* Ubuntu 14.04 (not in a virtual environment)
* ROS Indigo (install found [here](http://wiki.ros.org/indigo/Installation/Ubuntu))
* Modern multi-core CPU, e.g. Intel Core i5
* At least 8 Gb of RAM
* Discrete Graphics Card, e.g. Nvidia GTX 650

**Note:** Valkyrie Gazebo simulator requires Gazebo 7 so other versions of Gazebo will have to be uninstalled or you will need to figure out a way to install them side-by-side if you wish to have multiple versions of Gazebo for your other robot needs.

# Install

## Install Gazebo and SRC Dependencies
Add the Gazebo7 repository and signing key.
```
sudo sh -c 'echo "deb http://packages.osrfoundation.org/gazebo/ubuntu-stable `lsb_release -cs` main" > /etc/apt/sources.list.d/gazebo-stable.list'
wget -O - http://packages.osrfoundation.org/gazebo.key | sudo apt-key add -
```
Add the SRCSim repository and signing keys.
```
sudo sh -c 'echo "deb http://srcsim.gazebosim.org/src trusty main" \ > /etc/apt/sources.list.d/src-latest.list'
wget -O - http://srcsim.gazebosim.org/src/src.key | sudo apt-key add -
wget -O - https://bintray.com/user/downloadSubjectPublicKey?username=bintray | sudo apt-key add -
```

Install Gazebo and SRC dependencies.
```
sudo apt-get update
sudo apt-get install gazebo7
sudo apt-get install ati-sensor-interface autotools-dev ca-certificates-java control-utils fonts-dejavu-extra freeglut3-dev hdf5-helpers imu-3dm-gx4-15 libatk-wrapper-java libatk-wrapper-java-jni libblas-dev libbullet2.82-dev libcf0 libdap-dev libdapserver7 libencode-locale-perl libfile-listing-perl libfont-afm-perl libgazebo7-dev libgdal-dev libgeos-dev libgif-dev libgsl0-dev libgsl0ldbl libgts-dev libhdf4-alt-dev libhdf5-dev libhtml-form-perl libhtml-format-perl libhtml-parser-perl libhtml-tagset-perl libhtml-tree-perl libhttp-cookies-perl libhttp-daemon-perl libhttp-date-perl libhttp-message-perl libhttp-negotiate-perl libignition-math2-dev libio-html-perl liblapack-dev libltdl-dev liblua5.1-0 liblua5.1-0-dev liblwp-mediatypes-perl liblwp-protocol-https-perl libncurses5-dev libnet-http-perl libnetcdf-dev libnetcdfc++4 libnetcdff5 libomniorb4-1 libomniorb4-dev libomnithread3-dev libomnithread3c2 libpgm-5.1-0 libplayerc++3.0 libplayerc++3.0-dev libplayerc3.0 libplayerc3.0-dev libplayercommon3.0-dev libplayercore3.0-dev libplayerdrivers3.0 libplayerdrivers3.0-dev libplayerinterface3.0-dev libplayerjpeg3.0 libplayerjpeg3.0-dev libplayertcp3.0 libplayertcp3.0-dev libplayerwkb3.0 libplayerwkb3.0-dev libprotobuf-dev libprotobuf-lite8 libprotoc-dev libprotoc8 libreadline-dev libreadline6-dev libsdformat4-dev libsimbody-dev libspatialite-dev libstatgrab9 libtar-dev libtbb-dev libtinfo-dev libtool libusb-1.0-0-dev libusb-1.0-doc libwebp-dev libwebpdemux1 libwww-perl libwww-robotrules-perl libxerces-c-dev libxml-parser-perl libxml-xpath-perl libxmlrpc-c++8 libxmlrpc-c++8-dev libxmlrpc-core-c3 libxmlrpc-core-c3-dev libzmq3 libzmq3-dev lua-bitop lua-posix nasa-common-cmake nasa-common-logging nasa-indigo-workspace omniidl omniorb omniorb-idl omniorb-nameserver protobuf-compiler python-h5py python-zmq robonet-tools robot-player-dev robot-variable robot-variable-smt ros-indigo-camera-calibration-parsers ros-indigo-camera-info-manager ros-indigo-control-toolbox ros-indigo-controller-interface ros-indigo-controller-manager ros-indigo-controller-manager-msgs ros-indigo-driver-base ros-indigo-effort-controllers ros-indigo-forward-command-controller ros-indigo-gazebo7-msgs ros-indigo-gazebo7-plugins ros-indigo-gazebo7-ros ros-indigo-hardware-interface ros-indigo-image-proc ros-indigo-joint-state-controller ros-indigo-log4cpp ros-indigo-ocl ros-indigo-polled-camera ros-indigo-position-controllers ros-indigo-realtime-tools ros-indigo-rtt ros-indigo-rtt-ros ros-indigo-rtt-rosclock ros-indigo-rtt-roscomm ros-indigo-rtt-rosgraph-msgs ros-indigo-rtt-rosnode ros-indigo-rtt-rospack ros-indigo-rtt-std-msgs ros-indigo-stereo-image-proc ros-indigo-transmission-interface rttlua-completion shared-memory-transport shared-memory-transport-utils turbodriver-api turbodriver-interface tzdata-java unixodbc unixodbc-dev val-config-files val-controller-manager-rtt val-deploy val-description val-gazebo val-hardware-interface val-hardware-msgs val-imu-3dm-gx4-15-interface val-imu-gazebo-interface val-robot-interface val-sensor-interfaces val-transmissions
```



## Install Oracle Java 8

Instruction can be found [here](http://ubuntuhandbook.org/index.php/2014/02/install-oracle-java-6-7-or-8-ubuntu-14-04/).

Also, you will need to set JAVA_HOME.
```
echo 'export JAVA_HOME=/usr/lib/jvm/java-8-oracle/' >> ~/.bashrc
```

## Install IHMC Software
Make sure you have an SSH key for your computer associated with your Github account. Directions for this can be found [here](https://help.github.com/articles/generating-an-ssh-key/).

You will also need vcstools and catkin tools installed.
```
sudo apt-get install python-vcstool python-catkin-tools
```

### Pull Down the Valkyrie Developer Workspace
```bash
git clone https://github.com/ihmcrobotics/ihmc_workspaces.git
mkdir -p ihmc_catkin_ws/src
cd ihmc_catkin_ws
catkin config --init --mkdirs --install --cmake-args -DCMAKE_BUILD_TYPE=Release
catkin config --extend /opt/nasa/indigo
cd src
vcs import < "$HOME"/ihmc_workspaces/catkin_workspaces/ihmc_valkyrie_developer_workspace.yaml
vcs custom --args checkout 0.8.2
cd ..
catkin build -s
source ~/.bashrc
```

### Get the IHMC networking ini file 
```
mkdir -p ${HOME}/.ihmc; curl https://raw.githubusercontent.com/ihmcrobotics/ihmc_ros_core/0.8.0/ihmc_ros_common/configurations/IHMCNetworkParametersTemplate.ini > ${HOME}/.ihmc/IHMCNetworkParameters.ini
```
## Download the IHMC Controller
```
wget -P $HOME/Downloads https://osrf-distributions.s3.amazonaws.com/srcsim/valkyrie_controller.0.8.2.tar.gz
tar -xvf ~/Downloads/valkyrie_controller.0.8.2.tar.gz -C ~/
```

## Download SRCSim code into a catkin workspace and configure the workspace
Instructions for creating a catkin workspace named `numl_catkin_ws`, feel free to rename or add to your existing workspace.
```
mkdir -p numl_catkin_ws/src
cd numl_catkin_ws
catkin config --init --mkdirs
catkin config --extend ~/ihmc_catkin_ws/install
cd src
hg clone https://bitbucket.org/osrf/srcsim/
cd ..
catkin build
```

Make sure ROS and your catkin workspace are sourced.
```
echo 'source /opt/ros/indigo/setup.bash' >> ~/.bashrc
echo 'source ~/numl_catkin_ws/devel/setup.bash' >> ~/.bashrc
```

## Download all the required Gazebo models
```
wget -P /tmp/ https://bitbucket.org/osrf/gazebo_models/get/default.tar.gz
mkdir -p $HOME/.gazebo/models
tar -xvf /tmp/default.tar.gz -C $HOME/.gazebo/models --strip 1
rm /tmp/default.tar.gz
```

## Other
Set IS_GAZEBO variable to true.
```
echo 'export IS_GAZEBO=true' >> ~/.bashrc
```
Increase real-time scheduling priority (rtprio) for group ros, which is required by the IHMC controller and add current user to ros group.

```
sudo bash -c 'echo "@ros - rtprio 99" > /etc/security/limits.d/ros-rtprio.conf'
sudo groupadd ros
sudo usermod -a -G ros $USER
```
**Note:** You will need to logout from your current session and log in to have these changes take place.