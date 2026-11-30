# GHOST
Brown University GHOST (Ghost Human Operator for Spot Teleoperation) Virtual Reality Project

**GHOST in the Robots: Real-Time Exocentric Dual-Robot VR Teleoperation from Onboard Cameras** (IEEE RA-L 2026)
· [Project page](https://h2r.github.io/GHOST/) · [arXiv](https://arxiv.org/abs/2608.29080)

This repo contains code for the Unity half of the GHOST system, which allows for robust VR robot teleoperation with immersive point-cloud visualization and intuitive gesture controls.

## System components

| Component | Repository | Runs on |
|---|---|---|
| Unity VR client | [h2r/GHOST](https://github.com/h2r/GHOST) (this repo) | Windows 10/11, NVIDIA GPU, Meta Quest 3 |
| ROS 2 server | [h2r/spot_ros2_multi_ws](https://github.com/h2r/spot_ros2_multi_ws) | Ubuntu 22.04, ROS 2 Humble |
| SpotObserver (perception) | [h2r/SpotObserver](https://github.com/h2r/SpotObserver) | Bundled here as prebuilt DLLs ([SpotObserver-release](https://github.com/fmz/SpotObserver-release) submodule) |

The server workspace includes these packages as submodules: [h2r/spot_ros2](https://github.com/h2r/spot_ros2) (Spot driver), [h2r/spot_ros2_multi](https://github.com/h2r/spot_ros2_multi) (multi-robot localization and coordination), [ROS#](https://github.com/siemens/ros-sharp) `file_server2` (rosbridge link to Unity), and [small_gicp](https://github.com/koide3/small_gicp) (LiDAR ICP).

## 1. ROS 2 server (Ubuntu 22.04, ROS 2 Humble)

Some submodule URLs use SSH, so you need a GitHub SSH key set up. See the [workspace README](https://github.com/h2r/spot_ros2_multi_ws) for a Docker alternative.

```bash
git clone --recursive git@github.com:h2r/spot_ros2_multi_ws.git
cd spot_ros2_multi_ws
rosdep install --from-paths src --ignore-src -r -y
(cd src/spot_ros2 && ./install_spot_ros2.sh)   # Spot SDK + driver deps
colcon build --symlink-install
source install/setup.bash

# one config per robot: set hostname / username / password
mkdir -p ~/spot_configs
cp src/spot_multi/configs/spot_gouger.yaml src/spot_multi/configs/spot_tusker.yaml ~/spot_configs/

./launch_multi_spot.sh   # starts everything in tmux
```

Or launch each part in its own terminal:

```bash
ros2 launch spot_driver spot_driver.launch.py config_file:=$HOME/spot_configs/spot_gouger.yaml
ros2 launch spot_driver spot_driver.launch.py config_file:=$HOME/spot_configs/spot_tusker.yaml
ros2 launch file_server2 ros_sharp_communication.launch.py   # rosbridge for Unity, port 9090
ros2 launch spot_multi spot_multi.launch.py
```

## 2. Unity VR client (Windows)

GHOST runs on Windows and has been tested with Meta headsets. We recommend the Meta Quest 3.

```bash
git clone --recursive https://github.com/h2r/GHOST.git   # --recursive fetches SpotObserver-release
cd GHOST
./SpotObserver-release/copy_dll.sh   # run in Git Bash; copies DLLs into Assets/Plugins/x86_64
```

If you already cloned without `--recursive`, run `git submodule update --init` first.

1. Install [Unity Hub](https://unity.com/download) and Unity **6000.2.8f1** (see `ProjectSettings/ProjectVersion.txt`). If Hub doesn't list it, get it from the [Unity archive](https://unity.com/releases/editor/archive). Select "Android Build Support" and its children from the "Platforms" menu.
2. In Unity Hub, select "Open", choose the GHOST folder, and confirm.
3. Open the `Assets/Scenes/ghost.unity` scene.
4. Point Unity at your ROS 2 server: type `t:RosConnector` in the Hierarchy search box, select every result, and set **Ros Bridge Server Url** to `ws://<server-ip>:9090`.
5. On each robot's `SpotObserverClient` component, set **Robot IP**, **Username** and **Password**. SpotObserver streams RGB-D directly from the robots, not through ROS.
6. Connect the headset with Meta Quest Link and press Play. GHOST runs on the PC in the Unity Editor, not as a standalone Quest app, because SpotObserver's CUDA DLLs need the PC's NVIDIA GPU.

To use GHOST with a different robot, you will need to upload the robot URDF through ROS# (`file_server2`).

## Notes

Git tracks all Unity assets according to unique IDs. All assets need to be created, moved, or renamed through Unity, so that Unity can manage the IDs and Git can keep track of everything.

See [CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidelines.
