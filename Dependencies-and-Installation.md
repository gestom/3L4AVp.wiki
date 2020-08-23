Our work was performed on machines running Ubuntu Linux 18.04 and using ROS Melodic. It should work with other distributions and versions but has not been tested.

First, make sure you have ROS Melodic, which can be downloaded here:

  `http://wiki.ros.org/melodic/Installation/Ubuntu`

You will also need the leg detector and bayesian filtering libraries, and libSVM:

  `sudo apt-get install liborocos-bfl-dev ros-melodic-leg-detector libsvm-dev libsvm-tools`

Create a catkin workspace.

Then, in the `src` folder, you will need to install the following packages:

  `git clone --branch deep-radar https://github.com/gestom/3L4AVp.git`

Then, run `catkin_make`

The SVM online learning requires you to move `radar/grid.py` into `~/.ros`, and to make it executable `chmod +x grid.py`

Finally, for Pointnet, you will also need install tensorflow. You should make sure you have the nvidia drivers installed correctly, and then run:

  `pip install h5py tensorflow-gpu`

Note that you can just install it without the `-gpu` flag, or without the nvidia drivers installed, which will run on the CPU, but this may affect real-time training performance and the results you get.