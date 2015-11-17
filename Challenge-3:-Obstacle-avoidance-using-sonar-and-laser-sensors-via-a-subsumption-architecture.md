## Preparation

Go to your repository, return in ```master``` branch and create a new one:
```bash
git checkout master
cd ~/catkin_ws/src/autonomous_systems_architectures/
git checkout -b challenge_3
```

Go to the ```autonomous_exploration/config/autonomous_explo.yaml``` and change these:

- ```calculate_target: False```
- ```velocities_architecture: 'subsumption'```

## Task

The task is to fill the function ```produceSpeedsSubsumption``` located [here](https://github.com/etsardou/autonomous_systems_architectures/blob/master/autonomous_exploration/src/speeds_assignment.py#L123). The idea is to use the code of challenges 1 and 2 and combine the two sets of velocities in a subsumption fashion. Do not pay attention to the [goal speeds](https://github.com/etsardou/autonomous_systems_architectures/blob/master/autonomous_exploration/src/speeds_assignment.py#L117) yet. 

## Points

10 out of 100