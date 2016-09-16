The following is the style guide for all code written for the NUML Valkyrie Project. Please follow this guide, but even if you are going to be that guy (or girl) and do your own thing, then at least **BE CONSISTENT**. There is nothing worse than trying to decipher someone's inconsistent code.

Also, please use meaningful variable/function/file/topic/etc. names and properly comment your code. This is a large project and meaningful names along with well commented code only makes everyone's lives easier when trying to do things.

For the most part, we will follow the [ROS Developers Guide](http://wiki.ros.org/DevelopersGuide). Highlights of the guide can be found below.

# Naming
For both Python and C++ follow the [ROS C++ Style Guide](http://wiki.ros.org/CppStyleGuide#Naming) naming convention. This was chosen so everyone only had to remember one naming style when switching between the two languages.

#### Highlights:

Resource         | Style                          | Example
:----------------|:-------------------------------|:----------
ROS Packages     | (repository_name)_under_scored | numl_val_demo_laser_viewer
ROS Topics       | under_scored                   | laser_scan
ROS Messages     | CamelCased                     | LaserScan.msg
ROS Nodes        | under_scored                   | *should be the same name as the file name
Files            | under_scored                   | running_hokuyo_laser(.launch, .cpp, .h, or, .py)
Classes          | CamelCased                     | HokuyoLaser
Function/Methods | camelCased                     | processingLaserData
Variables        | under_scored                   | current_laser_scan
Constants        | ALL_CAPITALS                   | ZERO_VECTOR
Global Variables | g_under_scored                 | g_seriously_dont_use_global_variables
Namespaces       | under_scored                   | valkyrie_sensor

* Note: Package names should all be prefaced with their repository name (i.e. all packages inside the `numl_val_demo` repository should be named "numl_val_demo_[package_name_here]")

# Specifics for Python

Follow ROS's [PyStyleGuide](http://wiki.ros.org/PyStyleGuide) (except for the naming convention, follow the C++ guide for that), which will tell you to follow the [PEP 8 Style Guide](https://www.python.org/dev/peps/pep-0008/).

#### Highlights:
* Use spaces instead of tabs (many IDEs/text editors will automatically convert tabs to spaces for you)
* Be consistent, use meaningful names, and add helpful comments!

# Specifics for C++ 
Follow ROS's [CppStyleGuide](http://wiki.ros.org/CppStyleGuide).

#### Highlights:
* Braces, both for open and close, go on their own line
* Block indentation is two spaces
* Be consistent, use meaningful names, and add helpful comments!
