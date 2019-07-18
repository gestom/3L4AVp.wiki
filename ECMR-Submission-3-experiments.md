### Datasets and code to replicate experiments of ECMR 2019 submission 3

#### Tested on Ubuntu 18.04 with ROS Melodic

#### To perform training and classification:

1. Download the code from this repository: `git clone https://github.com/gestom/3L4AVp.git`

2. Download the [dataset](https://drive.google.com/open?id=1YxJbbr8kPy7CBzawk8L8eXG9rqO35R7m) to some directory.

3. Move the code repository inside the catkin workspace, and run `catkin_make` to compile. If an error appears about missing person messages, run `catkin_make` again.

3.5 Optionally for SVM visualisation, copy over the _grid.py_ inside the repository to `~/.ros/` and make executable: `chmod +x grid.py`

4. Make sure the catkin workspace is sourced.

5. Run the launch file `roslaunch radar radar.launch`

6. In another window, run the rosbag dataset downloaded earlier: `rosbag play dataset.bag --clock`
Please note that if you are using the _grid.py_ visualisation and have slow disk io speeds, you may see slight different results as the visualisation slows the playback considerably causing the system to occasionally miss messages, impacting the SVM.
	If this is the case, either disable the visualisation (move/rename/delete _grid.py_), or slow down the rosbag by appending '-r 0.5' to the command for example, to playback at half speed.

7. You should now see the lidar, leg detector, radar points. and optionally also the SVM training image

This now creates a log file with the positions located in `~/.ros/log/latest` directory named _evaluator-4-stdout.log_

#### To perform sensor fusion and evaluation:



1. To recreate the graphs from our paper, move the log file created above inside the code you downloaded earlier, inside 3L4AVp/evaluation and rename it to _all.txt_

2. Run the **./process.sh** script. It should pass the aforementioned files through the sensor fusion module and draw results, which should look similar to Fig 3 and Fig 4 in the submitted paper.

2. Run process.sh to create the graphs. This will create all the images as .pdf files - all.pdf, haze.pdf, normal.pdf
	If you receive a complaint about okular not being recognised, this is just a program to open the files, you can skip this and open the pdfs manually.

