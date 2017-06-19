In each of the following terminals, SSH into the TK1 and source the setup.bash file

    roscore
    rosrun rosserial_python serial_node.py /dev/ttyACM0 (this is what allows us to talk to the teensyduino)
    rosrun week1tutorial talker.py
    rosrun week1tutorial keyboard.py

Use the arrow keys (while in the keyboard.py terminal) to control the car. Use the 'backspace' key as an e-brake. Hit 'q' to quit the keyboard.py program. For all other programs (in the other terminals), CTRL-C will quit their applications. 
Optional: open another terminal and run rostopic echo /drive_pwm to view the PWM values being sent to the teensyduino (and subsequently to the low-level motor controllers). This can be used to confirm any app is sending correct commands to the wheels, even when the motors are powered off. This testing technique should be used in initial development to ensure the car won't run itself into walls or off tables. 