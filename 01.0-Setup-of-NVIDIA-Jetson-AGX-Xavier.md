## Preconditions & Current Setup
Our setup includes the Jetson AGX, two D455 cameras, one IMU from Genesys (ADMA Slim) as well as several CAN-Sensors and actors (for example two motors, inverters, wheelspeed sensors, BMS, ...) as can be seen in the image below.
<p align="center">
  <img src = "https://github.com/Black-Forest-Formula-Team/bfft_formula-student_driverless/blob/main/img/bfft_autonomous_driving_setup_20210311.png" width=1000>
</p>

### Hardware
* [NVIDIA Jetson AGX Xavier](https://elinux.org/Jetson_AGX_Xavier) with 32 GB RAM, upgraded 512 GB SSD and upgraded Intel Wifi 8265 
* [Intel D455 Cameras (x2)](https://www.intelrealsense.com/depth-camera-d455/)
* [Genesys Adma Slim IMU](https://www.genesys-offenburg.de/en/products/adma-slim-mini-gnssinertial-system/)
* Some kind of [CAN Transceiver](https://medium.com/@ramin.nabati/enabling-can-on-nvidia-jetson-xavier-developer-kit-aaaa3c4d99c9), DB9 connectors, cables, pins and other basic electrical hardware

### Software
* Ubuntu 18.04 LTS
* Python 3.X
* ROS 1 Melodic
* JetPack 4.4

On the following pages you will find a detailed description how to setup our system communicating manly via CAN-bus (sensors and actors) and USB3.0 (cameras).


## Initial Setup of NVIDIA Jetson AGX Xavier
You will need a host pc with Ubuntu 18.04 (or 20.04 with a little hack described [here](https://forums.developer.nvidia.com/t/sdk-manager-ubuntu-20-04-lts/125711/2)) in order to flash the AGX. First, install the [NVIDIA SDK Manager](https://docs.nvidia.com/sdk-manager/download-run-sdkm/index.html) on the host pc. Now, create a NVIDIA account if you don't have one already. Login and run the SDK Manager ([Link](https://docs.nvidia.com/sdk-manager/download-run-sdkm/index.html)). Refer to the manual inside the AGX delivery box on how to set it into a flashable state. Make sure to add the Cuda libs (and others you might need) via SSH after flashing the AGX with the Jetpack software.

Step 1:

![Step_1_NVIDIA_SDK_Manager](https://github.com/Black-Forest-Formula-Team/bfft_formula-student_driverless/blob/main/img/Step_1_NVIDIA_SDK_Manager.png)

Step 2:

![Step_1_NVIDIA_SDK_Manager](https://github.com/Black-Forest-Formula-Team/bfft_formula-student_driverless/blob/main/img/Step_2_NVIDIA_SDK_Manager.png)

Now that the basic Jetpack is set up on the AGX we need to install all custom libraries we will use in order to get the system running. This process is described on the following pages:
1. [[Intel Kernel Patch and Open CV for AGX|01 Kernel Patch and Open_CV for Tegra on AGX]]
2. [[Library Installations for Python and ROS|01 Installation Libraries for Workspace (Python and ROS)]]
3. [[Tools and IDE |01 Tools and IDE]]
4. [[ROS Melodic Installation |01 Installation ROS 1 Melodic]]

When the installation described on these pages worked accordingly, you are now all set for the actual workspace setup as described here:
* [[Setup Catkin Workspace|02 Setup Catkin Workspace]]
 