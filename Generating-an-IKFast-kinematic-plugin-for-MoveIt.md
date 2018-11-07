## IKFast Plugin for MoveIt
In this quick writeup, we explore the steps to generate an IKFast plugin through OpenRave.

### Do I need to do this?
If you're an average user, probably not. The default kinematic solver that MoveIt uses (KDL) is quite good in the standard Revel configuration. If you require **super** fast kinematic computations or have modified your robot to have less or more than 6 DOF, generating an IKFast plugin may be desirable. 

### Yet another plugin generation tutorial?
Yes! There are already some great tutorials and information [here](http://docs.ros.org/jade/api/moveit_ikfast/html/doc/ikfast_tutorial.html) and [here](http://openrave.org/docs/latest_stable/openravepy/ikfast/#ik-types).

However, openrave is fairly finicky, and the environments and libraries that openrave uses on are continuously changing. The existing guides provide a snapshot of steps that worked at that time.

This guide does much the same, just forward in time. 

## Prerequisites
My system is running Ubuntu 16.04 on kernel 4.4.0-62-generic, running ROS Kinetic. Installed is openrave 8.0 according to [installation instructions](http://openrave.org/docs/0.8.2/install/).
My workspace contains all Svenzva code packages and their dependencies.

### Tutorial start
As a case study, I'll be generating an IKFast Plugin for a modified version of the Revel Robotic Arm with 5 joints instead of the standard 6. 

