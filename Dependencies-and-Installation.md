Before starting, you will need ROS:

  http://wiki.ros.org/melodic/Installation/Ubuntu

You will also need:

`sudo apt-get install liborocos-bfl-dev`
`sudo apt-get install ros-melodic-leg-detector`

Create a catkin workspace.

Then, in the src folder, you will need to install the following packages:

  `git clone --branch deep-radar https://github.com/gestom/3L4AVp.git`

Then, run `catkin_make`

To use online learning for radar-based human model (radar_detector_ol.cpp), make sure:

    You have libsvm (sudo apt-get install libsvm-dev libsvm-tools)
    You copy radar/grid.py into ~/.ros and make it executable chmod +x)

For the Pointnet, you will also need:

  `pip install h5py tensorflow-gpu`

