It is advised to launch the code in two stages. Initially, open a console and execute:

```bash
roslaunch autonomous_exploration all_except_exploration.launch
```

This will launch the simulator, the CRSM SLAM and rviz. Next you can launch the robot's controller:

```bash
roslaunch autonomous_exploration exploration_only.launch
```

Now your code should be running.