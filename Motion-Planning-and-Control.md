# Motion Planning and Control
## Purpose
The motion planning and control subsystem is responsible for safely moving each TurtleBot3 Waffle Pi from its current pose to a requested goal pose in both simulated and real-world environments. This subsystem uses the **ROS 2 Navigation2 (Nav2) stack**, to perform global path planning, local obstacle avoidance, velocity command generation and recovery behaviours.

Each robot runs its own **namespaced Nav2 instance** (e.g. /tb1/navigate_to_pose, /tb1/cmd_vel, /tb1/global_costmap and /tb1/local_costmap). Higher level systems (MTSP GUI, Task Server, etc) send goals to this subsystem like the [[Interaction and Execution]]. It uses the shared map and localization provided by the [[Perception and Mapping]] Subsystem.

# Main Files 

| File | Purpose |
| --- | --- |
| `src/smart_factory_bringup/launch/multi_robot_nav2_bringup.launch.py` | Main entry point — launches Nav2 for all robots (AMCL or SLAM mode) |
| `src/smart_factory_bringup/launch/nav2_bringup/bringup_launch.py` | Per-robot Nav2 bringup (localization + navigation)| 
| `src/smart_factory_bringup/launch/nav2_bringup/localization_launch.py` | enables the Nav2 to obtain the TurtleBot's pose estimate for global path planning, local control and recovery |
| `src/smart_factory_bringup/launch/nav2_bringup/navigation_launch.py` | Launches the controller, planner, bt_navigator, smoother, behaviour_server for navigation |
| `src/smart_factory_bringup/params/nav2_slam_params.yaml` | Core Nav2 parameters (costmaps, DWB, AMCL, etc.) |
| `src/smart_factory_bringup/launch/multi_robot_gazebo_bringup.launch.py` | Spawns the TurtleBots in Gazebo to run the simulation |
| `src/smart_factory_bringup/params/general_settings.yaml` | Lists the initial positions and namespace of the robots used in the simulation |

# Inputs & Outputs
## Inputs:
- Goal poses from Rviz, GUI (MTSP)
- Laser Scan data from (`/<robot>/scan`)
- Odometry and TF data. 
- A (`/map`) from AMCL after recording map from SLAM Mode

## Outputs:
- Velocity commands for (`/<robot>/cmd_vel`)
- Global and local costmaps + planned paths
- Navigation action feedback and results status
- Recovery behaviours when stuck

# Before Launching
Robots must be publishing namespaced topics: `/tb1/scan`, `/tb1/odom`, and TF.
- <robot> is replaced by the turtlebot number, therefore use tb1, tb2, and so on for each robot to obtain the appropriate namespaced robot.

## For **simulation**
Launch Gazebo first
- Otherwise there is no map for the simulated lidar to pick up

## In **real hardware**
Launch each robot using `namespaced_robot.launch.py` on the terminal when connected (via SSH) in the Turtlebot, and on the main computer terminal run the bringup for SLAM, to build the map, save it and then run AMCL with Nav2. 

# Launch (Independently)
Typically, Nav2 needs to sense the local area to be able to complete movement commands successfully as it plans a path that enables cmd_vel to send correct movement to the TurtleBots. 

Therefore at the very least to run Nav2 successfully, use SLAM Mode detailed below. However for more accurate localization, use AMCL.

## Simulation
**SLAM Mode** (Mapping & Exploration)
- Terminal 1 & 2:
`cd RS2/RS2_smart_factory/`

- Terminal 1:
`colcon build`

- Terminal 1 & 2:
`source install/setup.bash`

- Terminal 1:
`ros2 launch smart_factory_bringup multi_robot_gazebo_bringup.launch.py`

Terminal 2: 
`ros2 launch smart_factory_bringup multi_robot_nav2_bringup.launch.py use_sim_time:=true use_slam:=true`

In Terminal3:
`ros2 run nav2_map_server map_saver_cli   -f src/smart_factory_bringup/map/factory_merged`

## Simulation 
**AMCL Mode**  (Localization on a saved map)
- `ros2 launch smart_factory_bringup multi_robot_gazebo_bringup.launch.py`
- `ros2 launch smart_factory_bringup multi_robot_nav2_bringup.launch.py use_sim_time:=true use_slam:=false` map:=<map_location_on_system>

Can also not input the map:= as its defaulted to a location to /map/factory_merged in the system

## Real robot
- On turtlebot terminal:
`ros2 launch multi_robot_bringup namespaced_robot.launch.py namespace:=<robot_name>`

Replace robot_name with tb1, tb2, etc per TurtleBot terminal (each TurtleBot Terminal represents a different robot)

- Then in computer terminal:
`ros2 launch smart_factory_bringup multi_robot_nav2_bringup.launch.py use_slam:=true use_sim_time:=false`

- Save the map:
`ros2 run nav2_map_server map_saver_cli   -f src/smart_factory_bringup/map/factory_merged`

- To start AMCL with Nav2 run:
`ros2 launch smart_factory_bringup multi_robot_nav2_bringup.launch.py use_slam:=false use_sim_time:=false` map:=<map_location_on_system>

# Important Launch Arguments:
- use_slam:= : (true for SLAM mode, false for AMCL)
- use_sim_time:= : (true for simulation and false for real robot)
- map:= : path to saved map (AMCL only)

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

# Costmaps

Nav2 uses costmaps to represent where the robot can and cannot safely move. In this subsystem each robot has its own namespaced costmaps, for example `/tb1/global_costmap` and `/tb1/local_costmap`.

## Global Costmap

The global costmap is used by the `planner_server` to create a path from the robot's current position to the goal pose. It is based on the shared `/map` and runs in the `map` frame.

In this system the global costmap uses:
- `static_layer`: reads the saved or SLAM-generated map from `/map`
- `obstacle_layer`: adds obstacles detected from the robot's laser scan
- `inflation_layer`: adds a safety buffer around obstacles

This allows the global planner to avoid walls, shelves, blocked areas and unknown/unsafe regions when calculating the route.

## Local Costmap

The local costmap is used by the `controller_server` and DWB local planner to follow the global path while reacting to nearby obstacles. It runs in the robot's odometry frame and uses a rolling window around the robot.

In this system the local costmap is configured as a `4 m x 4 m` rolling window with `0.05 m` resolution. It uses:
- `obstacle_layer`: marks and clears nearby obstacles from `/<robot>/scan`
- `inflation_layer`: creates clearance around obstacles so the robot does not drive too close

The local costmap is important for real-time obstacle avoidance, especially when another robot, object, or person is near the TurtleBot.

## Costmap Topics

Useful costmap topics per robot include:
- `/<robot>/global_costmap/costmap`
- `/<robot>/local_costmap/costmap`
- `/<robot>/global_costmap/published_footprint`
- `/<robot>/local_costmap/published_footprint`

These can be viewed in RViz to check whether Nav2 is correctly detecting obstacles and applying obstacle clearance.

# Lifecycle Manager

Nav2 nodes are lifecycle nodes, meaning they do not immediately start fully active when launched. They move through lifecycle states such as unconfigured, inactive, active and finalized.

The `lifecycle_manager_navigation` node manages these transitions automatically. In this subsystem it activates the main Nav2 navigation nodes for each robot namespace, including:

- `controller_server`
- `smoother_server`
- `planner_server`
- `behavior_server`
- `bt_navigator`
- `waypoint_follower`
- `velocity_smoother`

When Nav2 launches successfully, the lifecycle manager configures and activates these nodes so that the navigation action server, planners, controllers, costmaps and recovery behaviours become available.

If the lifecycle manager fails, Nav2 may launch but the robot will not navigate because important nodes may remain inactive. This is why lifecycle manager logs are useful when troubleshooting Nav2 startup problems.

# Lifecycle Manager Order

Nav2 uses lifecycle nodes, so the main navigation nodes must be configured and activated before they can be used. The `lifecycle_manager_navigation` node manages this automatically for each robot namespace.

For each robot, the navigation lifecycle manager activates the Nav2 nodes in this order:

| Order | Node | Purpose |
| ---: | --- | --- |
| 1 | `controller_server` | Follows the path and generates velocity commands |
| 2 | `smoother_server` | Smooths planned paths before execution |
| 3 | `planner_server` | Calculates the global path to the goal |
| 4 | `behavior_server` | Runs recovery behaviours such as spin, backup and wait |
| 5 | `bt_navigator` | Runs the navigation behavior tree and exposes the `navigate_to_pose` action |
| 6 | `waypoint_follower` | Supports waypoint-based navigation |
| 7 | `velocity_smoother` | Smooths velocity commands before publishing to `/<robot>/cmd_vel` |

In AMCL mode, there are also lifecycle managers for localization:
- `lifecycle_manager_map_server` activates the shared `map_server`
- `lifecycle_manager_localization` activates each robot's `amcl` node

In SLAM mode, AMCL is skipped because `slam_toolbox` provides the live map and map-to-odom localization during mapping.

# Subsystem Interaction

## Interaction with Perception and Mapping

The motion planning and control subsystem depends on the perception and mapping subsystem for the robot's map, pose estimate and sensor data.

In SLAM mode:
- `slam_toolbox` uses `/<robot>/scan`, odometry and TF to build a live map.
- Each robot can publish its own SLAM map, such as `/<robot>/map`.
- The map merging system combines robot maps into the shared `/map`.
- Nav2 uses this map and the robot TF tree to plan and control movement while mapping is still running.

In AMCL mode:
- The saved map is loaded by `map_server` and published on `/map`.
- Each robot's `amcl` node uses `/map`, `/<robot>/scan`, odometry and TF to estimate the robot's pose.
- AMCL publishes the robot pose, such as `/<robot>/amcl_pose`, and provides the localization transform needed by Nav2.
- Nav2 then uses the shared map for global planning and live laser scans for obstacle avoidance.

The global costmap subscribes to `/map` and laser scan data, while the local costmap mainly uses `/<robot>/scan` and odometry to react to nearby obstacles.

## Interaction with Execution and GUI

The execution and interaction subsystem sends movement requests to Nav2 using each robot's namespaced `NavigateToPose` action server.

Examples:
- `/tb1/navigate_to_pose`
- `/tb2/navigate_to_pose`

The MTSP GUI and Task Server do not directly publish velocity commands. Instead, they send goal poses to Nav2. Nav2 then plans the path, avoids obstacles and publishes the final velocity command to:

- `/<robot>/cmd_vel`

The GUI also listens to mapping and localization topics so it can display robot state and send useful goals:
- `/map`
- `/tf`
- `/tf_static`
- `/<robot>/amcl_pose`
- `/<robot>/navigate_to_pose`

The GUI can also publish an initial pose to:
- `/<robot>/initialpose`

This is used in AMCL mode when the robot's estimated position needs to be corrected.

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
| Control Rate | `controller_frequency` | `5.0 Hz` | How often Nav2 updates control commands. Higher values react faster but use more CPU. |
| Speed Limits | `max_vel_x`, `max_vel_theta` | `0.12 m/s`, `0.6 rad/s` | Caps robot movement speed for safe indoor/factory navigation. |
| Goal Tolerance | `xy_goal_tolerance`, `yaw_goal_tolerance` | `0.25 m`, `0.25 rad` | Defines how close the robot must get before a goal is considered reached. |
| Local Costmap | `width`, `height`, `resolution` | `4 m`, `4 m`, `0.05 m/cell` | Defines the nearby obstacle map used for local avoidance. |
| Obstacle Buffer | `inflation_radius` | `0.20 m` | Adds clearance around obstacles so the robot does not plan too close to walls or objects. This ensures the distance the robot maintains from obstacles is at least 20cm. |
| Global Planner | `GridBased.plugin` | `nav2_navfn_planner/NavfnPlanner` | Main planner used to calculate paths across the map. |
| Unknown Space | `allow_unknown` | `true` | Allows planning through unexplored or unknown areas, useful during SLAM/exploration. |
| Localization | `robot_model_type` | `nav2_amcl::DifferentialMotionModel` | Assumes TurtleBot-style differential drive motion for AMCL localization. |
| SLAM Map Updates | `map_update_interval` | `0.5 s` | Controls how frequently the SLAM map is updated during mapping mode. |
| Recovery Behaviours | `spin`, `back_up`, `wait` | enabled | Defines basic behaviours Nav2 can use when the robot gets stuck. |
| Obstacle Layer | obstacle_max_range, raytrace_max_range, obstacle_min_range, raytrace_min_range | 3.5, 3.5, 0.12, 0.12 | Provides the area in which objects seen in the costmap obstacle layer appear and disappear |

# Limitation and Assumptions
- To ensure multiple robots can load successfully within the simulated and real environment, the TurtleBot positions are hard-coded. Additionally, each TurtleBot must be specified with their position in the map relative to one another. Changed in "general_settings.yaml"

- The multi robot system relies on the robot's slowing down and stopping to ensure they can manoeuvre around each other. Then one of the robots should take priority and move first while the other must wait. 

- The robots can get stuck at certain places on the map during navigation. Let the behaviour server recovery fix this. If not, send another Nav2 goal. If it gets stuck on the costmap near an obstacle, the simulation may need to be reset.

- Tuned to low safe speed for the real robots to prevent slipping and ensure the movement is smooth.

- The saved map from SLAM to AMCL should be accurate with good initial poses. Otherwise the pose is offset and leads to incorrect movement.

# Troubleshooting
**Robot isn't moving:**
- Check you are running the correct environment command 
(use_sim_time:=true) for simulation 
(use_sim_time:=false) for real robot system

- Go to general_settings.yaml and ensure all the turtlebots you are interacting with are placed correctly in gazebo with a unique name space (tb1, tb2, etc).

**Poor Localization:**
- Use the RViz `2D Pose Estimate` tool to set a better initial pose.
- Otherwise requires utilising SLAM to obtain a better map.
- Or restarting the AMCL simulation if the estimate was off.

**Nav2 fails to start:**
- Check the lifecycle manager logs.
- Ensure gazebo / real robots are running first before starting localization or navigation. TF data will not load. 
- `ros2 launch smart_factory_bringup multi_robot_gazebo_bringup.launch.py`

**Frequent Recoveries / getting stuck**
- Reduce the inflation radius so TurtleBot will actively move more and adjust .
- Improve map quality or add more clearance