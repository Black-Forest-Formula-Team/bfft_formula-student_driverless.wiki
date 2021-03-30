## Kernel Patch to use D455 IMU
Scroll down to: [Building from Source using Native Backend](https://github.com/IntelRealSense/librealsense/blob/master/doc/installation_jetson.md)

Clone librealsense SDK:
```
cd
git clone https://github.com/IntelRealSense/librealsense.git
cd librealsense/scripts
```
This will take some time to install from source:
```
sh patch-realsense-ubuntu-L4T.sh  
```
Follow instruction of [Intel for Ubuntu Installation](https://github.com/IntelRealSense/librealsense/blob/master/doc/installation.md):
```
cd ~/librealsense
sudo apt-get install git libssl-dev libusb-1.0-0-dev pkg-config libgtk-3-dev -y
./scripts/setup_udev_rules.sh  
mkdir build && cd build  
cmake .. -DBUILD_EXAMPLES=true -DCMAKE_BUILD_TYPE=release -DFORCE_RSUSB_BACKEND=false -DBUILD_WITH_CUDA=true && make -j$(($(nproc)-1)) && sudo make install
```

Now you should be able to run ```realsense-viewer``` to verify the correct installation!

## Install Open_CV for Tegra
Following the steps of [Elinux](https://elinux.org/Jetson/Installing_OpenCV):
```
sudo add-apt-repository universe
sudo apt-get update
```
```
# Some general development libraries
sudo apt-get -y install build-essential make cmake cmake-curses-gui g++
# libav video input/output development libraries
sudo apt-get -y install libavformat-dev libavutil-dev libswscale-dev
# Video4Linux camera development libraries
sudo apt-get -y install libv4l-dev
# Eigen3 math development libraries
sudo apt-get -y install libeigen3-dev
# OpenGL development libraries (to allow creating graphical windows)
sudo apt-get -y install libglew1.6-dev
# GTK development libraries (to allow creating graphical windows)
sudo apt-get -y install libgtk2.0-dev
```
Change version to something newer:
```
VERSION=3.4.4
cd ~/Downloads
rm ${VERSION}.zip
wget https://github.com/opencv/OpenCV/archive/${VERSION}.zip
```
```
unzip ${VERSION}.zip
mv opencv-${VERSION} ~/
```
```
cd ~/opencv-${VERSION}
mkdir build
cd build
cmake -DWITH_CUDA=ON -DCUDA_ARCH_BIN="3.2" -DCUDA_ARCH_PTX="" -DBUILD_TESTS=OFF -DBUILD_PERF_TESTS=OFF ..
```
```
cmake -DCMAKE_BUILD_TYPE=RELEASE -DWITH_CUBLAS=ON -DENABLE_FAST_MATH=ON -DCUDA_FAST_MATH=ON -DWITH_TBB=ON ..
```
```
cd ~/Downloads
rm ${VERSION}.zip
wget https://github.com/opencv/opencv_contrib/archive/${VERSION}.zip
unzip ${VERSION}.zip
mv opencv_contrib-${VERSION} ~/
cd ~/opencv-${VERSION}/build
cmake -DOPENCV_EXTRA_MODULES_PATH=~/opencv_contrib-${VERSION}/modules ..
```
```
ccmake ..
```
Will take some time:
```
make -j4
```
```
sudo make install
```
```
echo "# Use OpenCV and other custom-built libraries." >> ~/.bashrc
echo "export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/lib/" >> ~/.bashrc
source ~/.bashrc
sudo ldconfig
```

## Adding open_CV to ROS Path to be found by Realsense SDK
Make sure to add the path to open_cv and cv_bridge to the ROS path by adjusting the file ```/opt/ros/melodic/share/cv_bridge/cmake/cv_bridgeConfig.cmake``` as described [here](https://github.com/ros-perception/vision_opencv/issues/345).
In our case this means adding the installation path (open_cv is installed on the SSD) like the following:
```
cd /opt/ros/melodic/share/cv_bridge/cmake
sudo vim cv_bridgeConfig.cmake
```
Now press ```i``` to be able to manipulate the file. Next, change the following line:
* ```set(_include_dirs "include;/usr/include;/usr/include/opencv")```

to:
* ```set(_include_dirs "include;/usr/include;/SSD_512/opencv-3.4.4")```

After doing so press Esc and then type ```:wq``` and Enter to save the file.

<p align="center">
  <img src = "https://github.com/Black-Forest-Formula-Team/bfft_formula-student_driverless/blob/main/img/add_open_cv_path_to_ROS.png" width=1000>
</p>