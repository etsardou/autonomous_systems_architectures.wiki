## Preparation

Go to your repository, return in ```master``` branch and create a new one:
```bash
git checkout master
cd ~/catkin_ws/src/autonomous_systems_architectures/
git checkout -b challenge_9
```

Go to the ```autonomous_exploration/config/autonomous_explo.yaml``` and change these:

- ```calculate_target: True```
- ```velocities_architecture: 'motor_schema'```

## Task

The task is to fill the function ```produceSpeedsSubsumption``` located [here](https://github.com/etsardou/autonomous_systems_architectures/blob/master/autonomous_exploration/src/speeds_assignment.py#L123). The idea is to use the code of challenges 1, 2, 5, 6 and 7 and combine the three sets of velocities in a motor schema fashion.

## Points

10 out of 100