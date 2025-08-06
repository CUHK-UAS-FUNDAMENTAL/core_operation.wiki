### Clone PX4

```sh
git clone https://github.com/CUHK-UAS-FUNDAMENTAL/PX4-Autopilot.git
git checkout -b mav.sitl
git submodule update --init --recursive
bash ./PX4-Autopilot/Tools/setup/ubuntu.sh
```

### Build PX4
```sh
make px4_sitl gazebo-classic
```

### Launching Gazebo Classic with ROS Wrappers
```sh
cd <PX4-Autopilot_clone>
DONT_RUN=1 make px4_sitl_default gazebo-classic
source ~/catkin_ws/devel/setup.bash    # (optional)
source Tools/simulation/gazebo-classic/setup_gazebo.bash $(pwd) $(pwd)/build/px4_sitl_default
export ROS_PACKAGE_PATH=$ROS_PACKAGE_PATH:$(pwd)
export ROS_PACKAGE_PATH=$ROS_PACKAGE_PATH:$(pwd)/Tools/simulation/gazebo-classic/sitl_gazebo-classic
roslaunch px4 posix_sitl.launch    # plain SITL launch
roslaunch px4 mavros_posix_sitl.launch    # SITL and MAVROS
```