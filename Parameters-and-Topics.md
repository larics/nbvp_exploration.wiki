# Parameters

Parameters used in the shadowcasting-based NBV exploration planner are located in **nbvp_exploration/nbvp/config** folder and defined in the .yaml files. Each scenario has its own .yaml file. 

* ```resolution```: The OctoMap resolution (double)
* ```bbx_minX```: Minimum x-coordinate value of the scenario in the  ```global_frame``` . This bounds the frontier detection and not the path planning (double)
* ```bbx_manX```: Maximum x-coordinate value of the scenario in the  ```global_frame``` . This bounds the frontier detection and not the path planning (double)
* ```bbx_minY```: Minimum y-coordinate value of the scenario in the  ```global_frame``` . This bounds the frontier detection and not the path planning (double)
* ```bbx_maxY```: Maximum y-coordinate value of the scenario in the  ```global_frame``` . This bounds the frontier detection and not the path planning (double)
* ```bbx_minZ```: Minimum z-coordinate value of the scenario in the  ```global_frame``` . This bounds the frontier detection and not the path planning (double)
* ```bbx_maxZ```: Maximum z-coordinate value of the scenario in the  ```global_frame``` . This bounds the frontier detection and not the path planning (double)
* ```box_lenght```: Length of one side of the cube inside which we calculate information gain (double)
* ```k_gain```: Constant, used to scale exponential function in the information gain (double)
* ```lambda```: Constant, small lambda means that motion is cheap and gives priority to the information gain (double) 

# Topics

In order to successfully launch shadowcasting-based NBV exploration planner, you need to remap topics in the kopterworx\_exploration.launch. 

* ```cloud_in```: Input point cloud from LiDAR/camera ([sensor\_msgs/PointCloud2](http://docs.ros.org/en/melodic/api/sensor_msgs/html/msg/PointCloud2.html))
* ```odometry```: Current UAV odometry ([nav\_msgs/Odometry](http://docs.ros.org/en/melodic/api/nav_msgs/html/msg/Odometry.html))
* ```trajectory```: UAV command trajectory point ([trajectory\_msgs/MultiDOFJointTrajectoryPoint](http://docs.ros.org/en/api/trajectory_msgs/html/msg/MultiDOFJointTrajectoryPoint.html))