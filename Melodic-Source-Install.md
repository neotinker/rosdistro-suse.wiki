The goal of this project is to be able to follow the [ROS Melodic Source Install Doc](http://wiki.ros.org/melodic/Installation/Source).

For now, the "Prerequisites" section here overrides the "Prerequisites" section from the [ROS Melodic Source Install Doc](http://wiki.ros.org/melodic/Installation/Source).

## 1. Prerequisites
### 1.1 Installing bootstrap dependencies

SLE/openSUSE do not provide some of the packages required by ROS Melodic so we will need to add some extra repositories.

`$ sudo zypper --gpg-auto-import-keys ar -f -n "ROS Infrastructure" https://download.opensuse.org/repositories/home:/neotinker3:/ROS:/ROS1:/ros-infrastructure/15.3/home%3Aneotinker3%3AROS%3AROS1%3Aros-infrastructure.repo`

`$ sudo zypper --gpg-auto-import-keys ar -f -n "ROS External Dependencies" https://download.opensuse.org/repositories/home:/neotinker3:/ROS:/ROS1:/melodic:/external_dependencies/15.3/home%3Aneotinker3%3AROS%3AROS1%3Amelodic%3Aexternal_dependencies.repo`

`$ sudo zypper refresh`

You may be asked to trust the keys. Select 'Trust Always' unless you want to be asked periodically.

Next, install "base" OS packages.

`$ sudo zypper in gcc-c++ python2-rosdep python2-rosinstall_generator python2-wstool python2-rosinstall libboost_system1_66_0-devel libboost_chrono1_66_0-devel libboost_date_time1_66_0-devel libboost_serialization1_66_0-devel libboost_thread1_66_0-devel libboost_filesystem1_66_0-devel libboost_program_options1_66_0-devel liblz4-devel libboost_signals1_66_0-devel libboost_regex1_66_0-devel python3-vcstool ros_external_cmake_modules`

If you have X11 installed, you should already have these but if you encounter an error in compiling apps (ex. pcl_ros or gazebo_ros), then make sure these rpms are installed.

`$ sudo zypper in glew-devel sqlite3-devel proj-devel libxml2-devel python3-devel libXt-devel jsoncpp-devel libjpeg8-devel`

Install the ros_external_extras_suse rpm. This rpm is built from the rosdistro-suse project and contains alternate source.list files.

`$ sudo zypper in ros_external_extras_suse`

If you encounter a conflict between Poco and vtk due to the use of unixODBC and iodbc. I've included a version of Poco in the "External Dependency" repo that is build against iodbc. You may need to force the install of libiodbc-devel (from the OS) and poco-devel (from "External Dependencies). This will most likely pull in a few hundred packages.

### 1.2 Initialize rosdep

We include 2 alternate source.list files to handle package keys that haven't been pushed upstream to ROS. "10-suse.list" points to some additional yaml files that define keys to packages found in the "ROS Infrastructure" and "External Dependencies" projects. These will probably never be upstream'd until they get provided by SUSE/openSUSE. "15-suse-temp.list" points to yaml files that include keys to packages that haven't been pushed upstream but are going to be upstream'd at some point. The "15-suse-temp.list" file sometimes points to an empty yaml file.

`$ sudo rosdep init`

`$ sudo cp /usr/share/ros/10-suse.list.master /etc/ros/rosdep/sources.list.d/10-suse.list`

`$ sudo cp /usr/share/ros/15-suse-temp.list /etc/ros/rosdep/sources.list.d/15-suse-temp.list`

`$ rosdep update`

## 2. Installation

The only thing we do differently is to pass "-DPYTHON_EXECUTABLE=/usr/bin/python" to the "catkin_make_isolated" command in section "2.1.2 Building the catkin Workspace" of the ROS Melodic Source Install Doc. Without this option, we would build a mix of python2 & python3 packages and some packages will fail to build due to missing dependencies.

`$ ./src/catkin/bin/catkin_make_isolated --install -DCMAKE_BUILD_TYPE=Release -DPYTHON_EXECUTABLE=/usr/bin/python`

For everything else you can follow the direction in section ["2. Installation"](http://wiki.ros.org/melodic/Installation/Source#Installation) in the ROS Melodic Source Install Doc.