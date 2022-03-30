Trying to install all prerequisities from https://github.com/ConradKent/openvr_headset_ros

Found BUG when making https://github.com/ValveSoftware/openvr

It turns out it is known bug described here https://github.com/ValveSoftware/openvr/issues/1594

Done changes based on tutorial in bug description.

I will continue from part Install Process


---------------------

29.3.2022

Installing [roboology superbuild ](https://github.com/robotology/robotology-superbuild#source-installation)to have YARP and iCubSim, iCUb models... on this powerfull laptop.

And meanwhile Gazebo needed to be separatelly installed by this tutorial http://gazebosim.org/tutorials?tut=install_ubuntu. 

Installation was without bigger problems, we have yarp, icubsim, gazebo on Predator.


----------------------------------

29.-30.3.2022 

Back to [open vr headset ros](https://github.com/ConradKent/openvr_headset_ros) installation :

- [x] openCV
- [x] OpenGL/GLEW/SDL2
- [x] Steam and SteamVR
- [x] OpenVR prerequisities SDL2 and GLEW installed via apt
- [x] OpenVR - I think openvr was installed as pat of robotology superbuild, but i am not sure.
- [x] ROS - tutorial forwarding to [this page](http://wiki.ros.org/noetic/Installation/Ubuntu) and the first step is [this tutorial](https://help.ubuntu.com/community/Repositories/Ubuntu)
- [x] Gazebo
- [ ] Set up a Catkin Workspace