### Comparison of SEN-14001 (new) against SEN-10736 (old):

**SEN-14001**

* [Product page](https://learn.sparkfun.com/tutorials/9dof-razor-imu-m0-hookup-guide#getting-started-with-the-example-firmware)
* MPU-9250 : gyro, accel, magneto 
* No ROS package, but firmware and libraries on [Sparkfun Github repo - 9DOF_Razor_IMU](https://github.com/sparkfun/9DOF_Razor_IMU) 

**SEN-10736**

* [Product page](https://www.sparkfun.com/products/retired/10736) - this has been retired
* ITG-3200 : gyro
* ADXL345 : accel
* HMC5883L : magneto
* ROS support (includes firmware installation) on [Github repo - razor_imu_9dof](https://github.com/KristofRobot/razor_imu_9dof)

___

### Razor 9DoF IMU - SEN 14001 (experimental)

1. Follow directions for installing firmware. 
2. Develop/test Arduino code for calibration/operation. 
3. Add in rosserial package (like TeensyDuino). Cross your fingers and hope that it's straightforward to match up data types. 

___

### Notes 

* http://wiki.ros.org/rosserial_arduino/Tutorials 
* Possible cause of our issues: http://answers.ros.org/question/202174/rosserial_arduino-use-on-an-arduino-uno-with-imu-i2cwire-library/ 