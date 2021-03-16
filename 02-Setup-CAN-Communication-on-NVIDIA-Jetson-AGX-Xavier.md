## Software Setup
To be able to receive and send CAN bus data from a sensor to the AGX you need to setup and wire the hardware. Please follow the tutorial under [Enabling CAN on Nvidia Jetson Xavier Developer Kit](https://medium.com/@ramin.nabati/enabling-can-on-nvidia-jetson-xavier-developer-kit-aaaa3c4d99c9) and find more input in this [repo](https://github.com/hmxf/can_xavier). The important lines of the tutorials are mentioned below as step per step setup. Direct citations are marked with "".

"To make the above CAN controllers configuration automatically done at system startup, create a file named enable_CAN.sh in the root directory and make it executable:" (last line is modified/added to open vim directly)
```
touch /enable_CAN.sh
sudo chmod 755 /enable_CAN.sh
sudo vim /enable_CAN.sh
```
"To make the above CAN controllers configuration automatically done at system startup, create a file named enable_CAN.sh in the root directory and make it executable:" (changed the rate to 1Mbits, press ```i``` to be able to modify file and "Escape key" and then ```:wq``` to save and exit vim after copying the code below into the file)
```
#!/bin/bash
sudo busybox devmem 0x0c303000 32 0x0000C400
sudo busybox devmem 0x0c303008 32 0x0000C458
sudo busybox devmem 0x0c303010 32 0x0000C400
sudo busybox devmem 0x0c303018 32 0x0000C458
sudo modprobe can
sudo modprobe can_raw
sudo modprobe mttcan
sudo ip link set can0 type can bitrate 1000000 dbitrate 2000000 berr-reporting on fd on
sudo ip link set can1 type can bitrate 1000000 dbitrate 2000000 berr-reporting on fd on
sudo ip link set up can0
sudo ip link set up can1

exit 0
```
"If the file /etc/rc.local already exists on your Jetson Xavier, skip to the next step. If it does not exist, go ahead and create it by running the following commands in terminal:" (added last line to open vim directly)
```
printf '%s\n' '#!/bin/bash' 'exit 0' | sudo tee -a /etc/rc.local
sudo chmod +x /etc/rc.local
sudo vim /etc/rc.local
```
Another vim will open, press ```i``` to be able to modify file. "Add the following line to the/etc/rc.local file before the exit 0 line:" (and press "Escape key" and then ```:wq``` to save and exit vim after copying the code below into the file).
```
sh /enable_CAN.sh &
```
Now reboot the system and your CAN0 and CAN1 for the Jetson AGX are all set up and ready to be wired! Check if they are available by typing ifconfig, you should see the can0 and can1 listed with usb and eth:
```
ifconfig
```
## Hardware Setup
Follow part 2 of the already mentioned [Tutorial](https://medium.com/@ramin.nabati/enabling-can-on-nvidia-jetson-xavier-developer-kit-aaaa3c4d99c9) to wire the AGX to the CAN Tranceiver. For this project we only use CAN0 and connect the CAN transceiver pins to the AGX pins according to the layout of the tutorial. Make sure to always turn the AGX off and unplug the power source as well as grounding yourself before wiring anything! 
* Pin 1 - V++
* Pin 29 - RX
* Pin 30 - Ground
* Pin 31 - TX

Be aware that you will need a 120 Ohm resistor on each side when working with CAN bus and longer cable length. For very short cables it might work without one.

## Test CAN Setup
By running the following command after doing the setup stated above you should be able to see incoming CAN messages if you have a sensor connected.
```roslaunch bfft_can_bus_msgs_to_ros_topic CAN_to_Topic.launch```
<p align="center">
  <img src = "https://github.com/Black-Forest-Formula-Team/bfft_formula-student_driverless/blob/main/demo/start-CAN-bus-recording.gif" width=1000>
</p>

If you don't have a CAN-sensor at hand you can also you ```candump can0``` ([Link](http://manpages.ubuntu.com/manpages/bionic/man1/candump.1.html)) to simulate signals coming in.