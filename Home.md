# ROS on SUSE
## Introduction
The goal of this project is to build a usable setup for running ROS on SUSE.

To that end, we have setup several projects on [OBS (openSUSE Build Service)](https://build.opensuse.org/) to build ROS distros and their dependencies. The rosdistro-suse github repository is intended to fill the gap between ROS and SUSE. It holds alternate source.list files and some simple "HOWTOs" and notes.

You can point SLES/openSUSE at the repositories on OBS and install a base system but you won't be able to build any additional ROS packages needed without using the alternate source.list files that the rosdistro-suse project provides.

We are currently in the process of reorganizing and cleaning up our ROS projects on OBS. The older projects are subprojects directly under the [home:neotinker3:ROS](https://build.opensuse.org/project/show/home:neotinker3:ROS) project. We didn't want to cause any outages for the people using the older projects so the newer work is being done in a subprojects to the [home:neotinker3:ROS:ROS1](https://build.opensuse.org/project/show/home:neotinker3:ROS:ROS1) project and future work on ROS2 will be done under the [home:neotinker3:ROS:ROS2](https://build.opensuse.org/project/show/home:neotinker3:ROS:ROS2) project.

## RESOURCES
### ROS Infrastructure
These are the tools needed to build and work with the ROS. Using the ROS Infrastructure tools, you can perform source builds of ROS packages. Currently, we are only building these for x86_64. We may re-enable building these packages for other architectures. We would like to maintain a single ROS Infrastructure project for all of ROS but we might maintain a separate project for ROS2 if any incompatibilities arise.

[home:neotinker3:ROS:ROS1:ros-infrastructure](https://build.opensuse.org/project/show/home:neotinker3:ROS:ROS1:ros-infrastructure)

You can find alternate architectures in the older ros-infrastructure project but we aren't keeping them updated and I don't recommend using them. If you rely on these older builds, let us know.

[home:neotinker3:ROS:ros-infrastructure](https://build.opensuse.org/project/show/home:neotinker3:ROS:ros-infrastructure)

### External Dependencies
There are some packages that ROS needs which do not ship with SLE / openSUSE. For that we provide the "External Dependencies" projects. These dependencies vary between the OS releases and ROS distro releases and some of those differences are incompatible so we maintain the different OS and ROS versions in separate projects. Currently, we have the following External Dependencies projects.

- [home:neotinker3:ROS:ROS1:melodic:external_dependencies](https://build.opensuse.org/project/show/home:neotinker3:ROS:ROS1:melodic:external_dependencies)
- [home:neotinker3:ROS:ROS1:noetic:external_dependencies](https://build.opensuse.org/project/show/home:neotinker3:ROS:ROS1:noetic:external_dependencies)

### ROS Builds
We currently build Melodic and Noetic. If ROS releases another ROS1 distro, we will add it to our builds, otherwise Noetic is the final release of ROS1. Melodic **CAN NOT** be built for 15.4 since python2 no longer ships with 15.4. This means our Melodic builds may go away when 15.3 is no longer supported.

- [home:neotinker3:ROS:ROS1:melodic:15.3](https://build.opensuse.org/project/show/home:neotinker3:ROS:ROS1:melodic:15.3)
- [home:neotinker3:ROS:ROS1:noetic:15.3](https://build.opensuse.org/project/show/home:neotinker3:ROS:ROS1:noetic:15.3)
- [home:neotinker3:ROS:ROS1:noetic:15.4](https://build.opensuse.org/project/show/home:neotinker3:ROS:ROS1:noetic:15.4)