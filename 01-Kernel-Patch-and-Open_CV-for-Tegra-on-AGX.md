## Kernel Patch to use D455 IMU
Scroll down to: Building from Source using Native Backend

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