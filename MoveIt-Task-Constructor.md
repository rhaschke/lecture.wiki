# MoveIt Task Constructor

### Build packages

[Setup your catkin workspace](https://github.com/rhaschke/lecture/wiki/ROS-Introduction#catkin-tools) extending /opt/ros/melodic:
``` bash
sudo apt-get install ros-melodic-moveit ros-melodic-moveit-resources
catkin config --extend /opt/ros/melodic
# Clone MTC and panda_moveit_config
cd src
git clone -b tutorial https://github.com/ubi-agni/moveit_task_constructor.git
git clone https://github.com/ros-planning/panda_moveit_config.git
cd ..
# Fetch dependencies
rosdep install -y -q -n --from-paths src --ignore-src --rosdistro melodic
# Build
catkin build
```

### Run example

``` bash
source devel/setup.bash
roslaunch moveit_task_constructor_demo demo.launch
rosrun moveit_task_constructor_demo cartesian
```

### Setup `rviz`

* Add display `Motion Planning Tasks`