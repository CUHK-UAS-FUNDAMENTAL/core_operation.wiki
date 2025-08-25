## Compile MID-360 plugin first
```sh
cd catkin_ws/src # or other directories
git clone https://github.com/CUHK-UAS-FUNDAMENTAL/Mid360_simulation_plugin
cd ..
catkin_make
```

## Launch PX4 SITL
```sh
source ~/catkin_ws/devel/setup.bash # the workspace where plugin exists
cd <PX4-Autopilot_clone>
source Tools/simulation/gazebo-classic/setup_gazebo.bash $(pwd) $(pwd)/build/px4_sitl_default
export ROS_PACKAGE_PATH=$ROS_PACKAGE_PATH:$(pwd)
export ROS_PACKAGE_PATH=$ROS_PACKAGE_PATH:$(pwd)/Tools/simulation/gazebo-classic/sitl_gazebo-classic

cd <workspace>
roslaunch px4 mavros_posix_sitl_imav_indoor.launch
```