To install, follow the instructions on the install tab on the right.

The rosbags for the experiments can be found in the corresponding folders [HERE](https://drive.google.com/drive/folders/1ewSknUkwIgnAHL0Rj3UMIZwwnz311pxh?usp=sharing).

There is one folder corresponding to each experiment.

# Experiment 1

The smoke folder is for experiment 1.

To recreate this experiment, download the rosbag. Source your compiled 3L4AVp. Then run:

  `roslaunch radar radar-exp1.launch`
  `rosbag play --clock dataset-002.bag`


# Experiment 2

In the rosbags folder, moving is for experiment 2.

To recreate this experiment, download the rosbag. Source your compiled 3L4AVp. Then run:

  `roslaunch radar radar-exp2.launch`
  `rosbag play --clock radar2.bag`


# Experiment 3

Experiment 3's rosbags are in the _multi_ folder.

To recreate this experiment, download the rosbag. Source your compiled 3L4AVp. Then make sure the folder `~/.ros/log/latest` does not contain any `sensor_fusion` logs.

  `rm ~/.ros/log/latest/sensor_fusion*`  
  `roslaunch radar radar-exp3.launch`
  `rosbag play --clock one-before-training.bag`

This will train the networks.
For the purposes of recreating the graphs, we then remove the training information:

`echo "" > ~/.ros/log/latest/sensor-fusion-*.log && echo "" > ~/.ros/log/latest/evaluator-*.log`

We must start the ground truth module. cd to the multi folder and run the gt.py script.

Now, you can run the rosbag with multiple people walking round:

  `rosbag play --clock two.bag`


# Graphing the results

After each experiment, the results will be saved into `~/.ros/log/latest`

The important files are `evaluator.log` and `sensor_fusion.log`

Copy the sensor fusion log into the evaluator package, and you can run 

Note that this code is running non-deterministic algorithms, therefore your graphs will vary.

If your results take longer to converge than the reference version, it could be that the training is struggling to keep up with the incoming data.
Probably, this is because the methods are training on the CPU, perhaps a single core.
To fix this, ideally, you should make sure you are using the `tensorflow-gpu` rather than `tensorflow` python module, and make sure that tensorflow can see your GPU and is running the code there. Alternatively, you can slow down the replay of the rosbag eg. `rosbag play --clock file.bag -r 0.1` to run at 1/10th speed.
