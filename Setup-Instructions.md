# Ubuntu 16.04.4 LTS Desktop 32-Bit

* http://releases.ubuntu.com/16.04/

* Allow updates and extras during install

## Install prerequisites and clean up

`sudo apt-get install build-essential libgtk-3-dev` 

`sudo apt install git htop`

`sudo apt remove libreoffice*`

## Install ROS Kinetic

* http://wiki.ros.org/kinetic/Installation/Ubuntu

`sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'`

`sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116`

`sudo apt update`

`sudo apt upgrade`

`sudo apt-get install ros-kinetic-desktop-full`

`sudo rosdep init`

`rosdep update`

`echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc`

`source ~/.bashrc`

`sudo apt-get install python-rosinstall python-rosinstall-generator python-wstool build-essential`

## RealSense ROS Package Install:

* [Prerequisites](http://wiki.ros.org/librealsense#Installation_Prerequisites)

`wget -O enable_kernel_sources.sh http://bit.ly/en_krnl_src`

`bash ./enable_kernel_sources.sh`

* Sensor package

`sudo apt install ros-kinetic-librealsense ros-kinetic-realsense-camera`

`sudo reboot`

* Kernel 4.10 installation work-around

`sudo apt-get install libglfw3-dev`

`cd ~`

`git clone https://github.com/IntelRealSense/librealsense.git`

`cd librealsense`

`mkdir build && cd build`

`cmake ../`

`make && sudo make install`

`cd ..`

`sudo cp config/99-realsense-libusb.rules /etc/udev/rules.d/`

`sudo udevadm control --reload-rules && udevadm trigger`

`./scripts/patch-realsense-ubuntu-lts.sh`

`./scripts/patch-uvcvideo-ubuntu-mainline.sh`

`./scripts/patch-uvcvideo-16.04.simple.sh`

## Additional dependencies

`sudo apt install ros-kinetic-moveit ros-kinetic-pcl-ros`

## Setting dialout permission for Arbotix

* Replace yourUserAccount with the system account you are using

`sudo usermod -a -G dialout yourUserAccount`

`sudo reboot`

## Clone widowx_arm repository and build:

`mkdir -p ~/widowx_arm/src`

`cd ~/widowx_arm/src`

`git clone https://github.com/Interbotix/widowx_arm.git .`

`git clone https://github.com/Interbotix/arbotix_ros.git -b parallel_gripper`

`cd ~/widowx_arm`

`catkin_make`

## Update to Kernel 4.12.0

`sudo add-apt-repository ppa:teejee2008/ppa`

`sudo apt-get update && sudo apt-get install ukuu`

* Open Ukuu, select Kernel 4.12.0, and install using onscreen instructions

## Test SR300 installation

`realsense-viewer`

* Wait for program to connect to Realsense Camera

* Toggle Coded Light Depth Sensor and RGB Camera ON

* Observe and be free, it is functional

## Test execution without additional sensors

`cd ~/widowx_arm`

`source devel/setup.bash`

`roslaunch widowx_arm_bringup arm_moveit.launch sim:=false sr300:=false`

## Test execution with SR300 sensor

`cd ~/widowx_arm`

`source devel/setup.bash`

`roslaunch widowx_arm_bringup arm_moveit.launch sim:=false sr300:=true`