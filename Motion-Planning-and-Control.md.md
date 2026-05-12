# Motion Planning and Control
## Purpose
The motion planning and control subsystem is responsible for moving the TurtleBot3 Waffle Pi from its current pose to a requested goal pose in both simulated and real-world environments. This subsystem uses the ROS 2 Navigation2 Stack (Nav2), to perform global path planning, local obstacle avoidance, velocity command generation and recovery behaviours.

Each robot runs its own namespaced Nav2 instance, for e.g. /tb1/navigate_to_pose, /tb1/cmd_vel, /tb1/global_costmap and /tb1/local_costmap. Through the user interface (GUI), goals are sent to this subsystem to perform correct wheel motion. It uses the shared map and localization provided by the [[Perception and Mapping.md]] Subsystem, where it uses SLAM to generate a map which is saved so the Turtlebots can use AMCL to navigate.

# Files 

| File | Purpose |
| --- | --- |
| src/smart_factory_bringup/launch/multi_robot_nav2_bringup.launch.py | Main entry point — launches Nav2 for all robots (AMCL or SLAM mode) |
| src/smart_factory_bringup/launch/nav2_bringup/bringup_launch.py | Per-robot Nav2 bringup (localization + navigation)| 
| src/smart_factory_bringup/params/nav2_slam_params.yaml | Core Nav2 parameters (costmaps, DWB, AMCL, etc.) |
| src/smart_factory_bringup/launch/nav2_bringup/navigation_launch.py| Launches the controller, planner, bt_navigator, smoother, behaviour_server |
| src/smart_factory_bringup/launch/multi_robot_gazebo_bringup.launch.py | Spawns the TurtleBots in Gazebo to run the simulation |
| src/smart_factory_bringup/launch/nav2_bringup/localization_launch.py | enables the Nav2 to obtain the TurtleBot's pose estimate for global path planning, local control and recovery |
| src/smart_factory_bringup/params/general_settings.yaml | Lists the initial positions and namespace of the robots used in the simulation |


# Inputs & Outputs
## Inputs:
- Goal poses from Rviz, GUI (MTSP)
- Laser Scan data from each robot
- Odometry and TF data. 
- A map from AMCL Mode after recording map from SLAM Mode

## Outputs:
- Velocity commands for /tb1/cmd_vel
- Global and Local paths via costmaps
- Navigation results status
- Pose after it translates to a goal
- Recovery actions when robot is stuck 

# Before Launching
Robots must be publishing namespaced topics: `/<robot>/scan`, `/<robot>/odom`, and TF.
- <robot> is replaced by the turtlebot number, therefore use tb1, tb2, etc for each robot to obtain the appropriate namespaced robot.

For **simulation**: Launch Gazebo first.
- Otherwise there is no map for the simulated lidar to pick up

In **real hardware**: Launch each robot using `namespaced_robot.launch.py` on the terminal in the Turtlebot, and on the system run the bringup for SLAM, to build the map, save it and then run AMCL. 

# Launch (Independently)
Typically, Nav2 requires an ability to sense the local area to be able to complete movement commands successfully as it plans a path that enables cmd_vel to send correct movement to the TurtleBots. 

Therefore at the very least to run Nav2 successfully, use SLAM Mode detailed below. However for more accurate localization, use AMCL.
## Simulation (SLAM Mode to map and explore)

'cd RS2/RS2_smart_factory/'

'colcon build'
'source install/setup.bash'

In terminal1:
'ros2 launch smart_factory_bringup multi_robot_gazebo_bringup.launch.py'

In terminal2: 
'ros2 launch smart_factory_bringup multi_robot_nav2_bringup.launch.py use_sim_time:=true use_slam:=true'

In terminal3:
'ros2 run nav2_map_server map_saver_cli   -f src/smart_factory_bringup/map/factory_merged'

## Simulation (AMCL Mode for localization on a saved map)
'ros2 launch smart_factory_bringup multi_robot_nav2_bringup.launch.py use_sim_time:=true use_slam:=false' map:=<map_location_on_system>

Can also not input the map:= as its defaulted to a location to /map/factory_merged in the system

## Real robot
On turtlebot terminal:
'ros2 launch multi_robot_bringup namespaced_robot.launch.py namespace:=<robot_name>/

replace robot_name with tb1, tb2, etc per Turtlebot terminal (each Turtlebot Terminal represents a different robot)

Then in computer terminal:
'ros2 launch smart_factory_bringup multi_robot_nav2_bringup.launch.py use_slam:=true use_sim_time:=false'

Afterwards save the map generated, then run:
'ros2 launch smart_factory_bringup multi_robot_nav2_bringup.launch.py use_slam:=false use_sim_time:=false' map:=<map_location_on_system>

# Important Launch Arguments:
- use_slam → true for SLAM mode, false for AMCL
- use_sim_time (true for simulation and false for real robot)
- map → path to saved map (AMCL only)

# Expected Outcome
- The Nav2 Lifecycle nodes will activate for each robot
- /robot/navigate_to_pose action servers become available
- Global and local costmaps are published
- Robots are localized on the shared /map
- You can send goals via RViz or MTSP GUI

# Key Nodes (Per Robot Namespace)

## Navigation Nodes
- bt_navigator: Executes behavior tree for navigation goals
- planner_server: Global path planning (NavFn)
- controller_server: Local path following (DWB planner)
- behavior_server: Recovery behaviors (spin, backup, wait)
- smoother_server: Path smoothing
- velocity_smoother: velocity smoothing command
- lifecycle_manager_navigation - Manages Nav2 node lifecycle

## Localization & Mapping Nodes (use mainly by Perception and Mapping)
- amcl: Adaptive Monte Carlo Localization (AMCL mode)
- slam_toolbox: Map building (SLAM mode) 

# Parameters for Nav2 System
In: 'src/smart_factory_bringup/params/nav2_slam_params.yaml'

There are values that can be tuned to change how the robot's motion planning and control is influenced. 

| Area | Setting | Current Value | Why It Matters |
|---|---|---:|---|
| Launch Mode | `use_slam` | `false` default | Chooses between using a saved map with AMCL or building a map live with SLAM. |
| Robot Setup | `robots` in `general_settings.yaml` | `tb1` enabled | Defines which robot namespaces are launched and their starting poses. |
| Control Rate | `controller_frequency` | `15.0 Hz` | How often Nav2 updates control commands. Higher values react faster but use more CPU. |
| Speed Limits | `max_vel_x`, `max_vel_theta` | `0.12 m/s`, `0.6 rad/s` | Caps robot movement speed for safe indoor/factory navigation. |
| Goal Tolerance | `xy_goal_tolerance`, `yaw_goal_tolerance` | `0.25 m`, `0.25 rad` | Defines how close the robot must get before a goal is considered reached. |
| Local Costmap | `width`, `height`, `resolution` | `4 m`, `4 m`, `0.05 m/cell` | Defines the nearby obstacle map used for local avoidance. |
| Obstacle Buffer | `inflation_radius` | `0.20 m` | Adds clearance around obstacles so the robot does not plan too close to walls or objects. |
| Global Planner | `GridBased.plugin` | `nav2_navfn_planner/NavfnPlanner` | Main planner used to calculate paths across the map. |
| Unknown Space | `allow_unknown` | `true` | Allows planning through unexplored or unknown areas, useful during SLAM/exploration. |
| Localization | `robot_model_type` | `nav2_amcl::DifferentialMotionModel` | Assumes TurtleBot-style differential drive motion for AMCL localization. |
| SLAM Map Updates | `map_update_interval` | `0.5 s` | Controls how frequently the SLAM map is updated during mapping mode. |
| Recovery Behaviours | `spin`, `back_up`, `wait` | enabled | Defines basic behaviours Nav2 can use when the robot gets stuck. |
| Obstacle Layer | obstacle_max_range, raytrace_max_range, obstacle_min_range, raytrace_min_range | 3.5, 3.5, 0.12, 0.12 | Provides the area in which objects seen in the costmap obstacle layer appear and disappear |

# Limitation and Assumptions
- To ensure multiple robots can load successfully within the simulated and real environment, the TurtleBot positions are hard-coded. Additionally, each turtlebot must be specified with their position in the map relative to one another. Changed in "general_settings.yaml"

- An area to improve by adding a traffic controller, as the multi robot system relies on the robot's slowing down and stopping. Then one of the robots should move before the next robot does. 

- The robots can get stuck at certain places on the map during navigation. Let the behaviour server recovery fix this. If not, send another Nav2 goal.

- Tuned to low safe speed for the real robots to prevent slipping and ensure the movement is smooth.

- The saved map should be accurate with good initial poses. Otherwise the pose is offset and leads to incorrect movement.

# Troubleshooting
If the Robot isn't moving in the simulation:
- Check you are running the correct environment command 
(use_sim_time:=true) for simulation 
(use_sim_time:=false) for real robot system

- Go to general_settings.yaml and ensure all the turtlebots you are interacting with are placed correctly in gazebo with a unique name space (tb1, tb2, etc)

Poor Localization:
- Use the RViz "2D Pose Estimate" to set a better intiial pose