### Datasets and code to replicate experiments of ECMR 2019 submission 3

#### To perform training and classification:

1. Download [datasets](https://drive.google.com/drive/folders/1q-TYpEsXbOFAGEOiAsgqJq6W0uqpg2o8?usp=sharing) to some directory.
2. Download the code from this repository, compile the code and source the workspace
3. Run the launch file _roslaunch_ _radar_ _radar.launch_
4. In separate window run the downloaded rosbag labelled as _normal_ to start the training process. _rosbag_ _play_ _--clock_  _/path/to/rosbag/normal.bag_ (For evaluating the experiments for hazy conditions, after finishing the rosbag run rosbag labelled as _smoke_). This creates a log file with the positions located in _~/.ros/log/latest_ directory named _evaluator-4-stdout.log_

#### To perform sensor fusion and evaluation:

1. Go to the **evaluation** folder, which contains the **sensor_fusion** module version for offline processing and data evaluation. The folder should have log files **normal.txt** and **haze.txt**, which contain positions from the lidar-based *pedestrian detection* and *classification and learning* module.
1. Run the **./process.sh** script. It should pass the aforementioned files through the sensor fusion module and draw results, which should look similar to Fig 3 and Fig 4 in the submitted paper.