## Contents


### Installation 

The system was tested under Ubuntu 20.04 and using ROS Noetic. 

Create your catkin workspace: 
```
mkdir -p catkin_ws/src
```

Download the repository using: 
```
cd catkin_ws/src
git clone https://github.com/Zorrander/safety-projector-interface.git .
```

Install dependencies with rosdep: 
```
cd ..
rosdep install --from-paths src --ignore-src -r -y
```
Build the project:
```
source /opt/ros/noetic/setup.sh
catkin_make
```


### Start interface 

