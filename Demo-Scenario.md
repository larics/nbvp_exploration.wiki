To demonstrate the use of the shadowcasting-based NBV exploration planner, we used aparment scenario shown in the figure below.
The apartment scenario refers to a 10x20x3m space. The vehicle navigates through the environment to explore the entire space. 

For the experiments we use model of the a model of the Kopterworx quadcopter. The quadcopter is equipped with a LiDAR sensor, whose maximum
range is set to 20m in simulations.

To run the demo scenario, make sure to follow the [installation instructions](https://github.com/larics/nbvp_exploration/wiki/Installation-Instructions) and [launch the exploration planner](https://github.com/larics/nbvp_exploration/wiki/Launching-the-Exploration-Planner).

For the apartment scenario, the OctoMap ```resolution``` is 0.4m. 
The exploration progess is shown in the figures below.

The exploration is considered complete when the entire environment is explored and a complete map of the environment is created.