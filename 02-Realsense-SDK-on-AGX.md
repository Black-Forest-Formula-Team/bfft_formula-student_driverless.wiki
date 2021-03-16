## Installation
### Preconditions
You will need to have the Realsense Kernel Patch for the AGX as well as the open_cv lib for Tegra installed ([[Link|01 Kernel Patch and Open_CV for Tegra on AGX]]) before taking the next steps.
Next, follow the steps described in [[02 Setup Catkin Workspace]]

## Setup
Connect Intel D455 or similar Intel camera via USB3.0 (make sure that you use a 3.0 cable...). To check if ROS Realsense SDK works accordingly try out:
```roslaunch realsense2_camera demo_pointcloud.launch```

A pointcloud displayed in [Gazebo](https://wiki.ros.org/gazebo) should show up.


## Multiple Camera Setup
In order to connect two or more cameras like the D455 you need to modify the setup file ```rs_multiple_devices.launch``` XX 
**SCREENSHOT TBD**

After saving the modified launch file you can now start the ROS camera node via ```roslaunch realsense2_camera rs_multiple_devices.launch```


<object width="425" height="350">
  <param name="movie" value="https://github.com/Black-Forest-Formula-Team/bfft_formula-student_driverless/tree/main/video/start_multi_camera_node.mp4" />
  <param name="wmode" value="transparent" />
  <embed src="https://github.com/Black-Forest-Formula-Team/bfft_formula-student_driverless/tree/main/video/start_multi_camera_node.mp4"
         type="application/x-shockwave-flash"
         wmode="transparent" width="425" height="350" />
</object>
