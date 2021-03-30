## Usage examples
### Convenience scripts for AGX ROS remote control via Ethernet/Wifi
* [Scripts to enable remote control of AGX](https://github.com/Black-Forest-Formula-Team/bfft_scripts): Useful if no monitor is available to connect AGX to, for example when racecar is standing on the race track. Remote control needed to start & stop autonomous system or to copy the recorded data from AGX to Windows PC.
```
cd
git clone https://github.com/Black-Forest-Formula-Team/bfft_scripts.git
```

### Start autonomous system from Windows laptop
Starts the ROS Core and launch file for the Data collection.

_Double click on the startROS icon_


### Stop autonomous system from Windows laptop
Kills all ROS processes including ROSBAG recordings and converts CAN data to CSV.

_Double click on the stopROS icon_



### Copy CSV files with CAN-Data to Windows Laptop
copies the data from the AGX to the windows machine.

_Double click on the getData icon_

### Display Data in Tableau

_open the data_visualization.twb file_


## Check Status of ROS Master and Nodes
```rosgraph``` is a handy tool to see the running processes of ROS.
<p align="center">
  <img src = "https://github.com/Black-Forest-Formula-Team/bfft_formula-student_driverless/blob/main/demo/view-rosgraph.gif" width=1000>
</p>