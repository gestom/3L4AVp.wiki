### Datasets and code to replicate experiments of ECMR 2019 submission 3

To perform training and classification:

1. Download [datasets](https://drive.google.com/drive/folders/1q-TYpEsXbOFAGEOiAsgqJq6W0uqpg2o8?usp=sharing) to some directory.
2. Download the code from this repository, compile the code and source the workspace
3. Run the launch file _roslaunch_ _radar_ _radar.launch_
4. In separate window run the downloaded rosbag labelled as _no\_smoke_ to start the training process. (For evaluating the experiments for hazy conditions, after finishing the rosbag run rosbag labelled as _smoke_). This creates a log file with the positions located in _~/.ros/log/latest_ directory named _evaluator-4-stdout.log_

To perform sensor fusion and evaluation:

1. Go to the *scripts* folder, which contains the *sensor_fusion* module version for offline processing and data evaluation. The folder also 
1. Go to the repository directory and compile the code
1. Run the code _./compute_ _~/.ros/log/latest/evaluator-4-stdout.log_ _1_ 
1. Leading to results showing the evolution of the average error of Radar, Lidar, Kalman filter and switching filter
 