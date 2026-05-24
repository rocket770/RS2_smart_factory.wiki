# Perception and Mapping Detailed Flow

This is the lower-level companion to [Perception and Mapping](Perception-and-Mapping). It shows the important node, topic, service, and action handoffs that make the mapping subsystem work. Nav2 is still shown as a boundary because its internal planners, controllers, behavior tree, and lifecycle details are outside this subsystem.

The active robot namespaces come from `smart_factory_bringup/params/general_settings.yaml`. In this workspace they are `tb1` and `tb2`. In the diagrams, `<robot_ns>/...` means the same interface exists once per active robot namespace, for example `tb1/map` and `tb2/map`.

## SLAM Mode

```mermaid
flowchart LR
    RobotSource["Robot bringup or Gazebo"]
    Scan["&lt;robot_ns&gt;/scan"]
    OdomTf["TF: &lt;robot_ns&gt;/odom -> &lt;robot_ns&gt;/base_footprint"]
    MapAnchor["TF anchor: map -> &lt;robot_ns&gt;/map"]

    Slam["&lt;robot_ns&gt;/slam_toolbox"]
    RobotMap["&lt;robot_ns&gt;/map"]
    SlamSide["&lt;robot_ns&gt;/map_metadata and &lt;robot_ns&gt;/map_updates"]

    Merge["/merge_map"]
    SharedMap["/map"]
    Saver["/map_saver"]
    SaveService["/map_saver/save_map"]

    Explorer["/multi_robot_explorer"]
    ExplorerServices["/multi_robot_explorer/start, pause, stop, return_home, status"]
    Markers["/multi_robot_explorer/markers"]

    Nav2["External &lt;robot_ns&gt; Nav2 stack"]
    NavGoal["&lt;robot_ns&gt;/navigate_to_pose"]
    NavCostmap["&lt;robot_ns&gt;/global_costmap/costmap"]

    RobotSource --> Scan
    RobotSource --> OdomTf
    Scan --> Slam
    OdomTf --> Slam
    Slam --> RobotMap
    Slam -.-> SlamSide

    RobotMap --> Merge
    MapAnchor -.-> Merge
    Merge --> SharedMap

    SharedMap --> Saver
    SaveService -.-> Saver

    SharedMap --> Explorer
    ExplorerServices -.-> Explorer
    Explorer --> Markers
    Explorer -- "frontier or return-home goal" --> NavGoal
    NavGoal --> Nav2
    Nav2 --> NavCostmap
    NavCostmap --> Explorer

    SharedMap --> Nav2
    Scan --> Nav2
    OdomTf --> Nav2
```

In SLAM mode, the important path is:

`<robot_ns>/scan` and robot TF -> `<robot_ns>/slam_toolbox` -> `<robot_ns>/map` -> `/merge_map` -> `/map`

`/multi_robot_explorer` then reads `/map`, checks each robot's Nav2 global costmap, and sends frontier goals to `<robot_ns>/navigate_to_pose`. `/map_saver` saves the merged `/map` when `/map_saver/save_map` is called.

## AMCL Mode

```mermaid
flowchart LR
    SavedMap["Saved map YAML and image"]
    MapServer["/map_server"]
    SharedMap["/map"]

    RobotSource["Robot bringup or Gazebo"]
    Scan["&lt;robot_ns&gt;/scan"]
    OdomTf["TF: &lt;robot_ns&gt;/odom -> &lt;robot_ns&gt;/base_footprint"]

    InitialPose["&lt;robot_ns&gt;/initialpose"]
    Amcl["&lt;robot_ns&gt;/amcl"]
    LocalizationTf["Localization TF: map -> &lt;robot_ns&gt;/odom"]
    ParticleCloud["&lt;robot_ns&gt;/particle_cloud"]

    Nav2["External &lt;robot_ns&gt; Nav2 stack"]

    SavedMap --> MapServer
    MapServer --> SharedMap

    RobotSource --> Scan
    RobotSource --> OdomTf
    SharedMap --> Amcl
    Scan --> Amcl
    OdomTf --> Amcl
    InitialPose -.-> Amcl

    Amcl --> LocalizationTf
    Amcl --> ParticleCloud
    LocalizationTf --> Nav2
    SharedMap --> Nav2
    Scan --> Nav2
    OdomTf --> Nav2
```

In AMCL mode, the important path is:

Saved map YAML and image -> `/map_server` -> `/map` -> `<robot_ns>/amcl`

Each AMCL node uses the shared `/map`, namespaced scan data, and robot TF to publish the robot's localization transform. AMCL mode does not run SLAM Toolbox, map merging, map saving, or frontier exploration.

## Interface Summary

| Node | Mode | Important inputs | Important outputs |
| --- | --- | --- | --- |
| `<robot_ns>/slam_toolbox` | SLAM | `<robot_ns>/scan`; robot odom/base TF | `<robot_ns>/map`; `<robot_ns>/map_metadata`; `<robot_ns>/map_updates` |
| `/merge_map` | SLAM | `<robot_ns>/map` topics matching `^/tb\d+/map$`; map-frame TF anchors | `/map` |
| `/map_saver` | SLAM | `/map`; `/map_saver/save_map` service request | Saved map YAML and image |
| `/multi_robot_explorer` | SLAM | `/map`; shared and namespaced TF; `<robot_ns>/global_costmap/costmap`; explorer control services | `<robot_ns>/navigate_to_pose` action goals; `/multi_robot_explorer/markers` |
| `/map_server` | AMCL | Saved map YAML and image | `/map` |
| `<robot_ns>/amcl` | AMCL | `/map`; `<robot_ns>/scan`; robot odom/base TF; optional `<robot_ns>/initialpose` | Localization TF; `<robot_ns>/particle_cloud` |
| `<robot_ns>` Nav2 stack | Both | `/map`; `<robot_ns>/scan`; robot TF; explorer goals in SLAM mode | `<robot_ns>/global_costmap/costmap`; `<robot_ns>/navigate_to_pose` action server |

Lifecycle managers and RViz are intentionally left out of the diagrams. They are important for startup and visualization, but they are not part of the map data path.
