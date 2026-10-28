# QKRT Auto-Aim Wiki

Welcome to the Auto-Aim sub-team! Our goal is to implement a failsafe autonomous aiming system for the sentry robot. This wiki teaches you how we do that, first at a conceptual level and then file-by-file in our actual code.

This wiki started as the 25/26 team leader (Avery's) notes from the Udemy course he took to properly understand how everything works and QKRT captain (Noah's) documents from the Auto-Nav GitWiki. Please contact them with any questions and concerns about this guide.

See [Future Ideas](https://github.com/qkrt-rm/qkrt-nav/wiki/Future-Ideas) to see our goals for this year and the coming years.

# How this wiki is organized

Environment Setup gets you a Linux machine to work on. Start here if you're new:

1. [Ubuntu Virtual Machine Installation](https://github.com/qkrt-rm/qkrt-nav/wiki/Ubuntu-VM-Installation): getting Ubuntu 22.04 running in VirtualBox if you don't have a Linux machine
1. [ROS2 & Git Installation](https://github.com/qkrt-rm/qkrt-nav/wiki/ROS2-&-Git-Installation): installing ROS2 and Git on Ubuntu
1. [Setting Up the Auto-Aim Repository](https://github.com/qkrt-rm/qkrt-nav/wiki/Setting-Up-the-AutoNav-Repository): setting up our codebase and installing necessary dependencies

Tutorials get you writing code. Each one walks you through creating a workspace, a package, and a working publisher/subscriber pair. Pick your language:

1. [ROS2 Tutorial (Python)](https://github.com/qkrt-rm/qkrt-nav/wiki/ROS2-Tutorial-(Python))
1. [ROS2 Tutorial (C++)](https://github.com/qkrt-rm/qkrt-nav/wiki/ROS2-Tutorial-(C++))

Concepts pages teach the theory. Read them in order if you're new:

1. [ROS2 Basics](https://github.com/qkrt-rm/qkrt-nav/wiki/ROS2-Basics): what ROS2 is, workspaces, colcon, sourcing, nodes/topics, debugging commands
1. [TF, URDF and Gazebo](https://github.com/qkrt-rm/qkrt-nav/wiki/TF,-URDF-and-Gazebo): frames, transforms, the robot model, simulation
1. [Path Planning](https://github.com/qkrt-rm/qkrt-nav/wiki/Path-Planning): maps, graphs, occupancy grids, A*/Dijkstra
1. [Path Execution](https://github.com/qkrt-rm/qkrt-nav/wiki/Path-Execution): the execution loop, PID, DWA/DWB motion planners
1. [Costmaps and Obstacle Avoidance](https://github.com/qkrt-rm/qkrt-nav/wiki/Costmaps-and-Obstacle-Avoidance): costmaps and their layers
1. [Sensing (Interoceptive and Exteroceptive)](https://github.com/qkrt-rm/qkrt-nav/wiki/Interoceptive-and-Exteroceptive-Sensing): odometry, mecanum kinematics, the IMU, lidar and cameras
1. [Localization](https://github.com/qkrt-rm/qkrt-nav/wiki/Localization): reference frames, transformation theory, AMCL
1. [Behavior Trees](https://github.com/qkrt-rm/qkrt-nav/wiki/Behavior-Trees): BT nodes, ticks, ports, blackboards, the BT navigator
1. [Nav2 Architecture](https://github.com/qkrt-rm/qkrt-nav/wiki/Nav2-Architecture): lifecycle nodes, the map server, QoS, servers and plugins
1. [Full Stack Overview](https://github.com/qkrt-rm/qkrt-nav/wiki/Full-Stack-Overview): the whole pipeline, end to end

Our Code pages document what we actually built. Start with [System Architecture](https://github.com/qkrt-rm/qkrt-nav/wiki/System-Architecture) (the pipeline, topic map, and TF tree), then dive into whichever package you're working on:

1. [sentry_bringup](https://github.com/qkrt-rm/qkrt-nav/wiki/sentry_bringup): launch files, laser merger, cmd_vel gimbal rotator
1. [sentry_communication](https://github.com/qkrt-rm/qkrt-nav/wiki/sentry_communication): the serial bridge to the MCB (comm_hub.py)
1. [sentry_description](https://github.com/qkrt-rm/qkrt-nav/wiki/sentry_description): URDF/Xacro model, meshes, RViz configs, Gazebo worlds
1. [sentry_localization](https://github.com/qkrt-rm/qkrt-nav/wiki/sentry_localization): EKF, SLAM, AMCL, maps
1. [sentry_navigation](https://github.com/qkrt-rm/qkrt-nav/wiki/sentry_navigation): Nav2 configs, behavior trees, mission logic
1. [omni_pursuit_controller](https://github.com/qkrt-rm/qkrt-nav/wiki/omni_pursuit_controller): our custom Nav2 controller plugin (C++)

Each concept page links to the code that implements it, and each code page links back to the theory.

Hardware & Status pages cover the practical side:

1. [Ubuntu VM Installation](https://github.com/qkrt-rm/qkrt-nav/wiki/Ubuntu-VM-Installation): see Environment Setup above
1. [Setup and Operation](https://github.com/qkrt-rm/qkrt-nav/wiki/Setup-and-Operation): physical robot startup, SSH/wifi, dependency install, build, udev rules, and all the launch commands
1. [README (status & bugs)](https://github.com/qkrt-rm/qkrt-nav#readme): see below

# What lives in the README instead

***
The [README](https://github.com/qkrt-rm/qkrt-nav#readme) at the root of the repo holds only what changes with the code and must be versioned with it: current status, the hardware sign-verification checklist, known bugs, and the TODO list. If you're about to touch the physical robot, read the README first. Seriously.

# More resources

There are not many coding examples here for each of the topics. All the coding examples this guide is based on live here, organized similarly to this wiki:

https://github.com/AntoBrandi/Self-Driving-and-ROS-2-Learn-by-Doing-Plan-Navigation

You may have to dig to find more information.

# Image credits

Figures marked (borrowed) were taken from the Udemy course materials and are copyrighted by their original authors; they are reproduced here for internal educational use. The originals can be found in this Google Drive folder:

https://drive.google.com/drive/folders/1Ac334C9GRzpmB9dQyl0CDKbpv_og1yDF
