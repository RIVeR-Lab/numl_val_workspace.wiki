# Repository Organization
![](https://github.com/RIVeR-Lab/numl_val_workspace/blob/master/images/Valkyrie%20Repository%20Organization.jpg)

To install all the above repositories, follow the instructions found [here](https://github.com/RIVeR-Lab/numl_val_workspace).

# Code Organization
New ROS packages should go inside the appropriate repository. Package names should all be prefaced with their repository name (i.e. all packages inside the `numl_val_demo` repository should be named "numl_val_demo_[package_name_here]"). All packages should have a README.md giving a brief overview of the package and any instructions necessary to use the package.

Additionally, packages should follow the folder structure below:

Directory/File   | Contains   
:----------------|:---------------
`/src`           | Folder with source files (i.e. .cpp files)  
`/scripts`       | Folder with executable scripts (i.e. .py files)
`/include`       | Folder with C++ header files
`/launch`        | Folder with ROS launch files
`/msg`           | Folder with ROS msg files
`/srv`           | Folder with ROS srv files
`CMakeLists.txt` | Cmake build file
`package.xml`    | Required ROS file
`README.md`      | File to explain package


***
Next, make sure to checkout the [[Code Style Guide]]!