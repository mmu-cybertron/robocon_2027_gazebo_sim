# Gazebo Simulation of Robocon 2026 (Cybertron)

## 1. Setup (first time only)

Open a terminal and go to the workspace folder (the one that contains `src/`):

```bash
cd <path/to/this/repository>
```

Source ROS 2:

```bash
source /opt/ros/$ROS_DISTRO/setup.bash
```

Install the project's dependencies:

```bash
rosdep install -i --from-path src --rosdistro $ROS_DISTRO -y
```

Build the workspace:

```bash
colcon build --symlink-install
```

> [!NOTE]
> Re-run `colcon build` whenever you add or change packages.

## 2. Run the simulation

In **every new terminal**, from the workspace folder, source both ROS 2 and the workspace:

```bash
source /opt/ros/jazzy/setup.bash
source install/setup.bash
```

Start the simulation:

```bash
ros2 launch nav2_test robot_sim.launch.py
```

The robot spawns in the middle of the map, underneath the second level. Use Gazebo's **Move** tool to drag it out into the open.

## 3. Drive the robot

Open a second terminal, source it as described in [step 2](#2-run-the-simulation), then run:

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard --ros-args -r cmd_vel:=/cmd_vel
```

Keep this terminal focused and use the keys shown on screen to drive.

## 4. Record a run (optional)

In another sourced terminal, record the camera and odometry topics (press `Ctrl+C` to stop):

```bash
ros2 bag record --use-sim-time -o ~/robot_run /camera/image /odom
```

Convert the recording to an MP4 video:

```bash
ros2 bag to_video ~/robot_run \
  --topic /camera/image \
  --output ~/robot_run.mp4 \
  --fps 24 \
  --codec mp4v
```

> [!TIP]
> Change `~/robot_run` to save somewhere else. Recording fails if the output folder already exists, so pick a new name or delete the old one first.
