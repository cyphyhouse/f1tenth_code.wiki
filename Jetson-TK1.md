### Jetson TK1:

1. Follow directions in [pamphlet](https://developer.nvidia.com/linux-tegra-r215) for Force Recovery Mode. Download to host Linux machine (follow detailed [step-by-step](http://developer2.download.nvidia.com/embedded/L4T/r21_Release_v5.0/l4t_quick_start_guide.txt?wwQREdOjT82VgxjHOmu3-VuUo9NbIjSDNTjwwW1veStTtepvAw-xZu_w9B_Q8VHoFM8qREkYkqb25joBJRY7dN2kQY_TjZXdn-PTfekYLe-80UKjg54D5EvAR3bTQ6xxEFNa0Sp1iEquxjFqQVTZzzlWT5F6uw))

2. After all that, hook up the display, keyboard, mouse and boot up the OS .

3. [Enable USB 3.0](http://www.jetsonhacks.com/2014/11/08/jetson-tk1-linux-tegra-l4t-21-1-enable-usb-3-0/)

4. Connect ethernet ([_see Note 4_](https://github.com/cyphyhouse/f1tenth_code/wiki/Jetson-TK1#note-4)). Go to System Settings/Software & Updates and check all the repos (e.g. universe, multiverse, etc.) 

5. Install [Grinch kernel](http://www.jetsonhacks.com/2015/05/26/install-grinch-kernel-for-l4t-21-3-on-nvidia-jetson-tk1/)

6. Set up auto-complete for command-line: [_see Note 1_](https://github.com/cyphyhouse/f1tenth_code/wiki/Jetson-TK1#note-1)

7. [Install CUDA](http://elinux.org/Jetson/Installing_CUDA) (cuda-toolkit-7-0) and just download the .deb linked to "Toolkit for L4T" (don't need to follow link/download Jetpack)

8. [Install OpenCV](http://elinux.org/Jetson/Installing_OpenCV) (public version in case we want to use SURF/SIFT in future and for updates): [_see Note 2_](https://github.com/cyphyhouse/f1tenth_code/wiki/Jetson-TK1#note-2)

9. [Install ROS Indigo](http://wiki.ros.org/indigo/Installation/UbuntuARM)

10. Set up ROS environment: [_see Note 3_](https://github.com/cyphyhouse/f1tenth_code/wiki/Jetson-TK1#note-3)

___

### Notes 

#### Note 1
```
sudo apt-get install bash-completion command-not-found
sudo apt-file update &>/dev/null
sudo update-command-not-found &>/dev/null
exit

wget https://github.com/opencv/opencv/archive/3.1.0.zip
unzip opencv-3.1.0.zip
mv opencv-3.1.0 ~/

cd ~/opencv-3.1.0
mkdir build
cd build
cmake -DWITH_CUDA=ON -DCUDA_ARCH_BIN="3.2" -DCUDA_ARCH_PTX="" -DBUILD_TESTS=OFF -DBUILD_PERF_TESTS=OFF ..

make -j4

sudo make install

echo "# Use OpenCV and other custom-built libraries." >> ~/.bashrc
echo "export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/lib/" >> ~/.bashrc
source ~/.bashrc
sudo ldconfig
```

While testing examples, GPU examples did not work: "cannot find -lopencv_{contrib,gpu,legacy}" SOLVE LATER

#### Note 2

Discussion on OpenCV version specifically for Jetson TK1: [[http://www.jetsonhacks.com/2015/06/14/ros-opencv-and-opencv4tegra-on-the-nvidia-jetson-tk1/]]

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

#### Note 3
```
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/src
catkin_init_workspace
cd ..
catkin_make
source devel/setup.bash
```

#### Note 4
When outside of B14, you can provide internet access via shared internet in OS X (https://galem.wordpress.com/2014/10/14/configuring-the-raspberry-pi-to-share-a-macs-internet-connection/) or via Linux host machines (http://elinux.org/Jetson/Remote_Access#Not-as-easy_method:_Internet_Connection_Sharing_with_NetworkManager)



