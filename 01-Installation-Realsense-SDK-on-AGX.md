## Installation


## Setup
Connect Intel D455 or similar Intel camera via USB3.0 (make sure that you use a 3.0 cable...). To check if ROS Realsense SDK works accordingly try out:
```roslaunch realsense2_camera demo_pointcloud.launch```

A pointcloud displayed in [Gazebo](https://wiki.ros.org/gazebo) should show up.


## Multiple Camera Setup
In order to connect two or more cameras like the D455 you need to modify the setup file ```rs_multiple_devices.launch``` XX 
**SCREENSHOT TBD**

After saving the modified launch file you can now start the ROS camera node via ```roslaunch realsense2_camera rs_multiple_devices.launch```