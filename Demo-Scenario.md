To demonstrate the use of the shadowcasting-based NBV exploration planner, we used aparment scenario shown in the figure below.
The apartment scenario refers to a 10x20x3m space. The vehicle navigates through the environment to explore the entire space.

Green path with green waypoints is the best path. Purple paths with yellow waypoints are other paths of the RRT. a) The initial tree with selected path leading towards upper right portion of the environment. Orange cuboids along the right path of the RRT illustrate the volume where the information gain is computed. b) The second iteration with tree leading towards the right of the environment. c) The third iteration leading towards the left portion of the environment. d) Exploration finished and the final map of the environment obtained after third iteration. 

<a href="url"><img src="https://github.com/larics/nbvp_exploration/blob/main/figures/OctomapExplorationHQ.jpg" height="500" width="660"></a>

For the experiments we use model of the a model of the Kopterworx quadcopter. The quadcopter is equipped with a LiDAR sensor, whose maximum
range is set to 20m in simulations.

To run the demo scenario, make sure to follow the [installation instructions](https://github.com/larics/nbvp_exploration/wiki/Installation-Instructions) and [launch the exploration planner](https://github.com/larics/nbvp_exploration/wiki/Launching-the-Exploration-Planner).

For the apartment scenario, the OctoMap ```resolution``` is 0.4m. 


The exploration of the large maze scenario is shown in the figure below.

<a href="url"><img src="https://github.com/larics/nbvp_exploration/blob/main/figures/explorationUAV.png" height="500" width="660"></a>

The exploration is considered complete when the entire environment is explored and a complete map of the environment is created.

<a href="url"><img src="https://github.com/larics/nbvp_exploration/blob/main/figures/large-maze-map.png" height="500" width="660"></a>
