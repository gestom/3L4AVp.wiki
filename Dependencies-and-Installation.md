Before starting, you will need ROS:

  http://wiki.ros.org/melodic/Installation/Ubuntu

You will also need:

`sudo apt-get install liborocos-bfl-dev`

Create a catkin workspace.

Then, in the src folder, you will need to install the following packages:

  `git clone https://github.com/gestom/3L4AVp.git`

  `git clone https://github.com/wg-perception/people.git`

  `git clone https://github.com/DLu/wu_ros_tools.git`

Then, run `catkin_make`

To use online learning for radar-based human model (radar_detector_ol.cpp), make sure:

    You have libsvm (sudo apt-get install libsvm-dev libsvm-tools)
    You have grid.py (must be executable chmod +x) in .ros

For the Pointnet, you will also need:

  `pip install h5py tensorflow-gpu`

