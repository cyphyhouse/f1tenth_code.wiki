How to run waypoint following on car:

DONE ON CAR:
1) Start up rosbridge server
    -> `roslaunch rosbridge_server rosbridge_websocklet.launch`

2) Initialize serial python node
    -> `rosrun rosserial_python serial_node.py /dev/ttyACM1`

3) Initialize talker
    -> `rosrun week1tutorial talker.py`

DONE THROUGH SSH:

4) Run STARL code
    In folder "newLib":
    -> `./run.sh`

5) Run controller on car
    -> `rosrun week1tutorial waypoint.py`