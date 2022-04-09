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
- [x] OpenVR - bug https://github.com/ValveSoftware/openvr/issues/1594 manually solved
- [x] ROS - tutorial forwarding to [this page](http://wiki.ros.org/noetic/Installation/Ubuntu) and the first step is [this tutorial](https://help.ubuntu.com/community/Repositories/Ubuntu)
- [x] Gazebo
- [x] Set up a Catkin Workspace


Install process
- [x] TurtleBot - there was one step missing in tutorial :  git clone https://github.com/ROBOTIS-GIT/turtlebot3_msgs.git

- [ ] Hector Quadrotor 

- [ ] Install openvr_headset_ros - failed
```
CMake Error at /opt/ros/noetic/share/catkin/cmake/catkinConfig.cmake:83 (find_package):
  Could not find a package configuration file provided by "openvr_ros"
```

so i found openvr ros repo https://github.com/sharif1093/openvr_ros , clone to catkin_ws/src and run catkin_make and this error occured

```
CMake Error at /home/sabina/catkin_ws/devel/share/openvr_ros/cmake/openvr_rosConfig.cmake:173 (message):
  Project 'openvr_headset_ros' tried to find library 'openvr_ros'.  The
  library is neither a target nor built/installed properly.  Did you compile
  project 'openvr_ros'? Did you find_package() it before the subdirectory
  containing its code is included?
Call Stack (most recent call first):
  /opt/ros/noetic/share/catkin/cmake/catkinConfig.cmake:76 (find_package)
  openvr_headset_ros/CMakeLists.txt:10 (find_package)
```


I will try to install prerequisities of [OpenVR ros](https://github.com/sharif1093/openvr_ros). 

- [x]  Install SteamCMD
- [x]  Install SteamVR - was already installed
- [x]  Install udev.rules - chcked that rules ( /lib/udev/rules.d/60-steam-vr.rules) are as they should be
- [x] Install OpenVR - was already installed
- [x] Clone the openvr_ros package into your catkin workspac
- [ ] catkin_make - not working, end with error

```
/usr/bin/ld: /usr/local/lib/libopenvr_api.a(strtools_public.cpp.o): in function `Format[abi:cxx11](char const*, ...)':
strtools_public.cpp:(.text+0x64e): undefined reference to `AssertMsg(bool, char const*)'
/usr/bin/ld: strtools_public.cpp:(.text+0x7bc): undefined reference to `AssertMsg(bool, char const*)'
collect2: error: ld returned 1 exit status
make[2]: *** [openvr_ros/openvr_ros/CMakeFiles/track_publisher_node.dir/build.make:102: /home/sabina/catkin_ws/devel/lib/openvr_ros/track_publisher_node] Error 1
make[1]: *** [CMakeFiles/Makefile2:1728: openvr_ros/openvr_ros/CMakeFiles/track_publisher_node.dir/all] Error 2
make: *** [Makefile:141: all] Error 2
Invoking "make -j12 -l12" failed
```


Trying to fix openVR code and make again.

- when openning openvr in clion, ide found many errors, so i am not sure, if i really fixed it, probably not... some includes missing, some typo errors in function names and so on
- especially pathtools.public.cpp has errors i dont know how to fix
- so it looks like we need to find the way to fix open vr code

----------------------------------------

2.4.2022

I tried to fix openVr program on my PC, able to compile and not overwriting standard assert.h .

-------------------------

4.4. 2022

I will try to install updated openVR on Predator.

I installed updated version and then catkin_make ended successfully :smile: 

So now i will try to test whether launching [openvr_ros](https://github.com/sharif1093/openvr_ros) works.

Testing `roslaunch openvr_ros start.launch` openVR with headset failed.

``` ... logging to /home/sabina/.ros/log/5dfc41b0-b3e9-11ec-8b4b-1d87e7ec04bc/roslaunch-screamer-6282.log
Checking log directory for disk usage. This may take a while.
Press Ctrl-C to interrupt
Done checking log file disk usage. Usage is <1GB.

Resource not found: digiexp_description
ROS path [0]=/opt/ros/noetic/share/ros
ROS path [1]=/home/sabina/catkin_ws/src
ROS path [2]=/opt/ros/noetic/share
The traceback for the exception was written to the log file
 ```

i updated start.launch file to 

`file="/home/sabina/catkin_ws/src/openvr_ros/openvr_ros/launch/load_model.launch"`

and there is another error

```
xacro: in-order processing became default in ROS Melodic. You can drop the option.
redefining global symbol: pi
when processing file: /home/sabina/catkin_ws/src/openvr_ros/openvr_ros/model/htc_vive.urdf.xacro
included from: /home/sabina/catkin_ws/src/openvr_ros/openvr_ros/model/environment.urdf.xacro
resource not found: digiexp_description
ROS path [0]=/opt/ros/noetic/share/ros
ROS path [1]=/home/sabina/catkin_ws/src
ROS path [2]=/opt/ros/noetic/share
when processing file: /home/sabina/catkin_ws/src/openvr_ros/openvr_ros/model/htc_vive.urdf.xacro
included from: /home/sabina/catkin_ws/src/openvr_ros/openvr_ros/model/environment.urdf.xacro
RLException: while processing /home/sabina/catkin_ws/src/openvr_ros/openvr_ros/launch/load_model.launch:
Invalid <param> tag: Cannot load command parameter [robot_description]: command [['xacro', '--inorder', '/home/sabina/catkin_ws/src/openvr_ros/openvr_ros/model/environment.urdf.xacro']] returned with code [2]. 

Param xml is <param name="robot_description" command="xacro --inorder $(arg model)"/>
The traceback for the exception was written to the log file
```
also fix by changing to 

`~/catkin_ws/src/openvr_ros/openvr_ros/model`

in log there is meny of new errors

`/usr/bin/env: ‘python’: No such file or directory` fix this by making soft link`

rviz opened, but there are still some errors

![Screenshot_from_2022-04-04_10-01-59](uploads/4cd11bcce808afbc81fd54b43dec4670/Screenshot_from_2022-04-04_10-01-59.png)

```
ERROR: cannot launch node of type [robot_state_publisher/state_publisher]: Cannot locate node of type [state_publisher] in package [robot_state_publisher]. Make sure file exists in package path and permission is set to executable (chmod +x)
```

Solved the first error by [changing type in load_model.launch](https://answers.ros.org/question/357672/cannot-locate-node-of-type-state_publisher/)

Now, we can see hmd and controller in openVR ros .

![Screenshot_from_2022-04-04_12-20-36](uploads/bdb38434d3a6330a0f59951f00975c4c/Screenshot_from_2022-04-04_12-20-36.png)

So now, openVR ros can run from ~/catkin_ws/devel like roslaunch openvr_ros start.launch.



--------------------------

Still have the same problem with making openVr headset ros :disappointed: 

```
CMake Error at /home/sabina/catkin_ws/devel/share/openvr_ros/cmake/openvr_rosConfig.cmake:173 (message):
  Project 'openvr_headset_ros' tried to find library 'openvr_ros'.  The
  library is neither a target nor built/installed properly.  Did you compile
  project 'openvr_ros'? Did you find_package() it before the subdirectory
  containing its code is included?
Call Stack (most recent call first):
  /opt/ros/noetic/share/catkin/cmake/catkinConfig.cmake:76 (find_package)
  openvr_headset_ros/CMakeLists.txt:10 (find_package)


-- Configuring incomplete, errors occurred!
See also "/home/sabina/catkin_ws/build/CMakeFiles/CMakeOutput.log".
See also "/home/sabina/catkin_ws/build/CMakeFiles/CMakeError.log".
Invoking "cmake" failed
```

Point : whatever i change in openvr_rosConfig.cmake when running catkin_make it willbe rewrited back.

The first line says: 
generated from catkin/cmake/template/pkgConfig.cmake.in

That fie does not exist, but maybe openvr_ros.pc has sth to do with this. >But f i change sth, after catkin make it chenges are returned back.


--------------------------------
5.-7. 4. 

We started t comuncate with Cat and Conrad and try to make updates to make soft run.


------------------------------------
7.4.2022

This someimes occurs when i try to launch app that use VR, for example testing on Astral Slidel
![image](uploads/68d48c5ee4f3da80ea9311946787ba20/image.png)

Trying to install such libs :

- [x] libxtst.so.6 - sudo apt-get install libxtst6:i386
- [x] libxrandr.so.2 - looks like it was already installed
- [x] libxrender.so.1 - looks like it was already installed
- [x] libxi.so.6 - sudo apt-get install libxi6 libgconf-2-4
- [x] libgobjct-2.0.so.0 - based on [this](https://packages.ubuntu.com/search?searchon=contents&keywords=libgobject-2.0.so.0&mode=exactfilename&suite=xenial&arch=any) this is part of libglib2.0-0 (already installed)
- [x] libglib-2.0.so.0 - also this is part of libglib2.0-0 (already installed)
- [x] libgio-2.0.so.0 - part of libglib2.0-dev package (already installed)
- [x] libgtk-x11-2.0.so.0 - (already installed)
- [ ] libpipewire-0.3.so.0
```
sabina@screamer:~$ sudo apt install libpipewire-0.3-0
Reading package lists... Done
Building dependency tree       
Reading state information... Done
E: Unable to locate package libpipewire-0.3-0
E: Couldn't find any package by glob 'libpipewire-0.3-0'
```

- [ ] libpulsa.so.0 - found only libpulse-dev (already installed)
- [ ] libgdk_pixbuf-2.0.so.0 - found only libgdk-pixbuf2.0-dev (already installed)
- [ ] libva.so.2 - found only libva-dev package, installed by sudo apt-get install -y libva-dev 
- [x] libva-drm.so.2 - (already installed)
- [x] libva-x11.so.2  - (already installed)
- [ ] libvdpau.so.1 - found only libvdpau-dev, instsalled by sudo apt-get install -y libvdpau-dev
- [x] libbz2.so.1.0 - sudo apt-get install -y libbz2-1.0 (already installed)


---------------------------------
8.4. 

installed libs, the same error occurs

i found [this issue](https://askubuntu.com/questions/776080/error-you-are-missing-the-following-32-bit-libraries-and-steam-may-not-run-li)
so i am installing 32b packages by sudo apt update && sudo apt install libxtst6:i386 libxrandr2:i386 libglib2.0-0:i386 libgtk2.0-0:i386 libpulse0:i386 libgdk-pixbuf2.0-0:i386 -y

it think it worked bcs there are only these few errors now
![image](uploads/2094e53eb374eb67fc9ec4025ca7ef62/image.png)

okay, so lets install other 32 bit libs.
i run 
- sudo apt-get install libbz2-1.0:i386
- sudo apt install libva-x11-2:i386

yes, this is definitely doing something

![image](uploads/9f4f0c3ac9371abbe7dc84f402b4a6b2/image.png)

installed 
- libvdpau by sudo apt install libvdpau1:i386

- libva-drm by sudo apt install libva-drm2:i386

- pipewire by [this tutorial ](https://linuxconfig.org/how-to-install-pipewire-on-ubuntu-linux) I think i will try and maybe finish tutorial if needed from lab tomorrow

![image](uploads/02ac77c94a412ac67ea5edadce04d38b/image.png)

so probably we need to finish tutorial.

The tutorial with pipewire didnt work.

- after instalation sound doesnt work
- when running `pactl info` error occured
----------------------------------------------

9.4.2022

We are not able to launch any app in steamvr

![image](uploads/848f3d252b0550e098c5579811a3d3dd/image.png)
![image](uploads/5311d02d3f36b4eba232195794f3b6a0/image.png)

i wrote an issue to steamvr, so maybe they will can help.