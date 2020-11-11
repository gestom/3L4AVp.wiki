To install, follow the instructions on the install tab on the right.

The rosbags for the experiments can be found in the corresponding folders [HERE](https://drive.google.com/drive/folders/1ewSknUkwIgnAHL0Rj3UMIZwwnz311pxh?usp=sharing).

There is one folder corresponding to each experiment.

Note that the results of each experiment are saved into `~/.ros/log/latest`. At the bottom of the page, there is a section on how to create the graphs from these. If you run another experiment, it will overwrite the logs of the last one!

## Experiment 1

The rosbag is from the second batch, but you can use the first half as the first batch, for calibation. As mentioned in chapter 4.4.

To recreate this experiment, download the rosbags from the top of the page corresponding to experiment 1. Source your compiled 3L4AVp. Then run:

  `roslaunch radar radar-exp1.launch`

  `rosbag play --clock dataset-002.bag`


## Experiment 2

To recreate this experiment, download the rosbags from the top of the page corresponding to experiment 2. Source your compiled 3L4AVp. Then run:

  `roslaunch radar radar-exp2.launch`

  `rosbag play --clock radar2.bag`


## Experiment 3

To recreate this experiment, download the rosbags from the top of the page corresponding to experiment 3. Source your compiled 3L4AVp. Make sure the folder `~/.ros/log/latest` does not contain any `sensor_fusion` logs:  `rm ~/.ros/log/latest/sensor_fusion*`.

### Experiment 3 training phase

Then, source your environment, and launch the training: `roslaunch radar radar-exp3.launch personToTrack:=0` where `0` is the person index that will be evaluated in the sensor fusion results. Thus, to run the experiment evaluating the second person, re-run this section with the value set to `1`.

Run the rosbag: `rosbag play -r 0.1 --clock experiment_3_training.bag`, where `-r 0.1` tells the system to playback at 0.1x speed.
Use a faster or slower rate if your machine is more/less powerful.
Once the system is trained, you must remove the training logs using `echo "" > ~/.ros/log/latest/sensor_fusion-*-stdout.log && echo "" > ~/.ros/log/latest/evaluator-*-stdout.log` then you can run the evaluation.

### Experiment 3 evaluation phase

Run the rosbag with multiple people walking around:  `rosbag play --clock -r 0.1 experiment_3_testing.bag`

## Graphing the results

After each experiment, the results will be saved into `~/.ros/log/latest`

The important files are `eval-fixed.log` and `sensor_fusion.log`

In case of the first and second experiment, copy the `eval-fixed.log' file into the `evaluator/exp1` or `evaluator/exp2` package, and run `./postprocess.sh eval-fixed`. This will generate a pdf and a table with experimental results.

In case of the third experiment, copy the `eval-fixed.log' file into the `evaluator/exp3/first.txt` or `evaluator/exp3/second.txt` file and run `./postprocess.sh`. This will generate a pdf figure.

In case of the precision/recall experiment, copy the `' files into into the `evaluator/precrec/exp1` and `evaluator/precrec/exp2` folders and run `./precision_recall.sh`. This will generate a pdf figure.

### Disclaimer

Note that this code is running non-deterministic algorithms, therefore your graphs _will_ vary.
If your results take longer to converge than the reference version, it could be that the training is struggling to keep up with the incoming data.
Probably, this is because the methods are training on the CPU, perhaps a single core.
To fix this, ideally, you should make sure you are using the `tensorflow-gpu` rather than `tensorflow` python module, make sure the correct nvidia drivers are installed, and make sure that tensorflow can see your GPU and is running the code there. Alternatively, you can slow down the replay of the rosbag eg. `rosbag play --clock file.bag -r 0.1` to run at 1/10th speed.
