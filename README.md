# SLAM Frontier Exploration ROS2

A simulated rover that builds a map with SLAM Toolbox and navigates to frontiers with Nav2. This is the navigation/exploration project on its own, without the cylinder detector or pickup workflow.

Completed as part of [WinteROS 2025](https://gymkhana.iitb.ac.in/instiapp/event/winteros-bootcamp--electronics-and-robotics-club-c538d1c6), a ROS bootcamp conducted by the Electronics and Robotics Club (ERC), IIT Bombay. Package and model provenance is documented in [Attribution](docs/ATTRIBUTION.md).

![RViz map and LiDAR scan from the independent frontier run](docs/evidence/slam-frontier-rviz.png)

This screenshot was captured while the independent explorer was running. Nav2 accepted frontier goals during the same run. The map image shows explored free space, unknown space, obstacles, and live LiDAR points; it is a frame from an ongoing run rather than a claim that every cell was covered.

## Included packages

- `src/erc_ros2_navigation`: simulated robot, world, Gazebo bridges, SLAM/Nav2 configuration and launch files.
- `src/explore_lite`: frontier-search code with corrected centroids, distance scoring, reachable free-space goals, startup retry and progress handling.
- `src/erc_trajectory_server`: robot path publisher.
- `models/`: offline Gazebo models referenced by the world.

The same robot and exploration packages appear in [ROS2 Autonomous Pickup and Exploration](https://github.com/bhavyapatel0711/ROS2-autonomous-pickup-and-exploration), which extends this system with perception and manipulation. Each repository builds independently. The final pickup launch was excluded here because it needs packages outside this navigation project.

## Requirements and build

Ubuntu 24.04, [ROS 2 Jazzy](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html), [Gazebo Harmonic](https://gazebosim.org/docs/harmonic/install_ubuntu/), and a desktop/VNC display.

```bash
bash scripts/bootstrap_ubuntu.sh
source scripts/env.sh
```

## Run

Terminal 1 — Gazebo:

```bash
source scripts/env.sh
ros2 launch erc_ros2_navigation spawn_robot.launch.py rviz:=false
```

Terminal 2 — SLAM, Nav2 and the compact RViz map view:

```bash
source scripts/env.sh
ros2 launch erc_ros2_navigation navigation_with_slam.launch.py rviz_config:=frontier_demo.rviz
```

Wait until Terminal 2 reports **Managed nodes are active**. Terminal 3 — frontier exploration:

```bash
source scripts/env.sh
ros2 launch explore_lite explore.launch.py
```

Watch for `Nav2 accepted frontier goal` in Terminal 3. Stop in reverse order with Ctrl+C. Do not launch the final autonomous-pickup mission at the same time; it contains another Nav2 and SLAM instance.

## Evidence and provenance

- [RViz map screenshot](docs/evidence/slam-frontier-rviz.png).
- [Architecture and adapted upstream code](docs/ATTRIBUTION.md).

