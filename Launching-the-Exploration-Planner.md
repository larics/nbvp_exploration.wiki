If you **are not using** our simulation setup described in [installation instructions](https://github.com/larics/nbvp_exploration/wiki/Installation-Instructions), please check the [parameters](https://github.com/larics/nbvp_exploration/wiki/Parameters-and-Topics) in yaml files and remap [topics](https://github.com/larics/nbvp_exploration/wiki/Parameters-and-Topics) in the **kopterworx\_exploration.launch** before you launch the shadowcasting-based NBV exploration planner. 

The shadowcasting-based NBV exploration planner is launched as tmuxinator sessions as follows:

```sh
cd nbvp_exploration/startup/kopterworx_one_flying
./start.sh
```
To find out more about TMUX Keybinds please read [HOWTO.md](https://github.com/lmark1/uav_ros_simulation/blob/main/HOWTO.md).
When exploration starts, the planner calculates the next best goal, and you should see RRT nodes and the best path in RViz. 

More information about the demo can be found on the [demo](https://github.com/larics/nbvp_exploration/wiki/Demo-Scenario) page.