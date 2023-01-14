These are notes not instructions. Use them accordingly.

## Thoughts
For my initial testing, I'm using my ROS 1 ros-infrastructure repo and the Noetic external dependencies repo.
* It might make sense to move the ROS Infrastructure project out of the ROS1 subproject if it covers all versions of ROS
* Might require rethinking the layout of the External dependencies project if the Noetic project works with ROS2
* Im using openSUSE 15.4 for my initial testing. Since SLES 15 SP3 went out of support in Dec 2022, I think I will only build for SLE/openSUSE 15.4 going forward.

## Setup

A fresh install of openSUSE 15.4 should already have all the standard/update repos. I just need to add the ROS Infrastructure and External Dependencies.

`$ sudo zypper ar -f https://mirrorcache-us.opensuse.org/repositories/home:/neotinker3:/ROS:/ROS1:/ros-infrastructure/15.4/home%3Aneotinker3%3AROS%3AROS1%3Aros-infrastructure.repo`

`$ sudo zypper ar -f https://mirrorcache-us.opensuse.org/repositories/home:/neotinker3:/ROS:/ROS1:/noetic:/external_dependencies/15.4/home%3Aneotinker3%3AROS%3AROS1%3Anoetic%3Aexternal_dependencies.repo`

`$ sudo zypper refresh`

`$ sudo zypper up`

Install some basic tools

`$ sudo zypper in python3-rospkg python3-rosinstall_generator python3-rosdistro python3-rosdep python3-catkin_pkg python-rosdep-doc python3-vcstool`

Make a working directory and copy down the ROS2 source

`$ mkdir -p ros2/src`

`$ cd ros2`

`$ vcs import --input https://raw.githubusercontent.com/ros2/ros2/humble/ros2.repos src`

Initialize ROS key lookup tables. Adding overrides (10-suse.list & 15-suse-temp.list) for keys that have not been upstream'd.

`$ sudo rosdep init`

`$ sudo cp /usr/share/ros/10-suse.list.master /etc/ros/rosdep/sources.list.d/10-suse.list`

`$ sudo cp /usr/share/ros/15-suse-temp.list /etc/ros/rosdep/sources.list.d/15-suse-temp.list`

`$ rosdep update`

We tried the "rosdep install" command and saw a bunch of missing packages. So install them.

`$ sudo zypper in python3-devel python3-pytest python3-pytest-timeout yaml-cpp-devel libqt5-qtbase-common-devel libqt5-qtbase-devel cmake assimp-devel eigen3-devel libQt5OpenGL5 python3-nose  libconsole_bridge0_4 tinyxml-devel libcurl-devel cppcheck python3-numpy  python3-pycodestyle python3-netifaces libopenssl-devel tinyxml2-devel libX11-devel xorg-x11-devel Mesa-devel gmock python3-flake8 tango-icon-theme python3-pydot python3-pygraphviz python3-babeltrace python3-pykdl libbullet-devel  doxygen python3-matplotlib orocos-kdl-devel clang-tools opencv-devel benchmark-devel python3-qt5-devel python3-sip4-devel mypy python3-pytest-mock sqlite3-devel python3-lxml gtest python3-rosinstall-generator python3-Pillow`


`$ rosdep install --from-paths src --ignore-src -y --skip-keys "fastcdr rti-connext-dds-6.0.1 urdfdom_headers"`

Currently Need to resolve the following missing keys

> rosidl_cli: No definition of [python3-importlib-metadata] for OS [opensuse]

> launch: No definition of [python3-lark-parser] for OS [opensuse]

> fastrtps: No definition of [asio] for OS [opensuse]

> ament_pep257: No definition of [pydocstyle] for OS [opensuse]

> ignition_cmake2_vendor: No definition of [ignition-cmake2] for OS [opensuse]

> ros2doctor: No definition of [python3-importlib-metadata] for OS [opensuse]

> rcl_logging_spdlog: No definition of [spdlog] for OS [opensuse]

> spdlog_vendor: No definition of [spdlog] for OS [opensuse]

> rosidl_parser: No definition of [python3-lark-parser] for OS [opensuse]

> cyclonedds: No definition of [libcunit-dev] for OS [opensuse]

> launch_ros: No definition of [python3-importlib-metadata] for OS [opensuse]

> test_tracetools: No definition of [python3-pytest-cov] for OS [opensuse]

> osrf_pycommon: No definition of [python3-importlib-metadata] for OS [opensuse]

> tracetools_trace: No definition of [python3-lttng] for OS [opensuse]

> ament_package: No definition of [python3-importlib-resources] for OS [opensuse]

> iceoryx_hoofs: No definition of [libatomic] for OS [opensuse]

> zstd_vendor: No definition of [libzstd-dev] for OS [opensuse]

> ros2cli: No definition of [python3-packaging] for OS [opensuse]

> ament_xmllint: No definition of [libxml2-utils] for OS [opensuse]

> uncrustify_vendor: No definition of [uncrustify] for OS [opensuse]

> rcutils: No definition of [libatomic] for OS [opensuse]

> ament_pyflakes: No definition of [pyflakes3] for OS [opensuse]

> ament_clang_format: No definition of [clang-format] for OS [opensuse]

> rviz_ogre_vendor: No definition of [libxrandr] for OS [opensuse]

> sros2: No definition of [python3-importlib-resources] for OS [opensuse]

> ament_copyright: No definition of [python3-importlib-metadata] for OS [opensuse]

> pybind11_vendor: No definition of [pybind11-dev] for OS [opensuse]

> ros2pkg: No definition of [python3-importlib-resources] for OS [opensuse]

> rcl_yaml_param_parser: No definition of [yaml] for OS [opensuse]

> ignition_math6_vendor: No definition of [ignition-math6] for OS [opensuse]

> libcurl_vendor: No definition of [file] for OS [opensuse]

Added keys for each of these missing definitions and reran "rosdep install" command. Got a few more missing keys.

> ros2cli: No definition of [python3-argcomplete] for OS [opensuse]

> iceoryx_hoofs: No definition of [acl] for OS [opensuse]

> rviz_ogre_vendor: No definition of [libfreetype6-dev] for OS [opensuse]

> rosidl_cli: No definition of [python3-argcomplete] for OS [opensuse]

Added keys for each of these missing definitions and reran "rosdep install" command. Got another missing key.

> rviz_ogre_vendor: No definition of [libfreetype6] for OS [opensuse]

That was enough to get us installing dependencies. So now we can try building ROS2 packages.

ROS2 uses colcon to build packages which I haven't added to my ROS Infrastructure project so I'm stuck until I add it.