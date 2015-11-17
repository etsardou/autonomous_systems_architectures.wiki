## Preparation

Go to your repository, return in ```challenge_11``` (or 9, or 10)  branch and create a new one:
```bash
git checkout challenge_11
cd ~/catkin_ws/src/autonomous_systems_architectures/
git checkout -b challenge_12
```

## Task

The task is to alter the function ```aStar``` located [here](https://github.com/etsardou/autonomous_systems_architectures/blob/master/autonomous_exploration/src/path_planning.py#L39). As you notice the A* performace is quite poor, as it is deployed in the graph created by the map's cells (which are a lot).

The task is to create a more efficient variation of A* algorithm. One idea is to create a simple graph in the unoccupied space and deploy the A* there.

NOTE: This is quite harder than the other challenges

## Points

10 out of extra 50