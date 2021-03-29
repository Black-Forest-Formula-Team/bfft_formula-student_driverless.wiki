## Usage examples
### Convenience scripts for AGX ROS remote control via Ethernet/Wifi
* [Scripts to enable remote control of AGX](https://github.com/Black-Forest-Formula-Team/bfft_scripts): Useful if not monitor is available to connect AGX to, for example when racecar is standing on the race track. Remote control needed to start & stop autonomous system or to copy the recorded data from AGX to Windows PC.
```
cd
git clone https://github.com/Black-Forest-Formula-Team/bfft_scripts.git
```

### Start autonomous system from Windows laptop
```
sh ~/scripts/startROS.sh
```

### Stop autonomous system from Windows laptop
Kills all ROS processes including ROSBAG recodings
```
sh ~/scripts/stopROS.sh
```

### Convert ROSBAG to CSV file
```
sh ~/scripts/rosbagToCSV.sh
```

### Copy CSV files with CAN-Data to Windows Laptop
Make sure you are running these commands not on the AGX (with Ubuntu) but on a Laptop or PC with Windows. The purpose of this is to be able to copy the recorded and extracted CAN data now available in CSV files (one per topic) onto a Windows system and to display them using a tool of your choice. We are using Tableau for this. Automation of the copying and display process is currently in progress.

TBD

### Display Data in Tableau
TBD


## Check Status of ROS Master and Nodes
```rosgraph``` is a handy tool to see the running processes of ROS.
<p align="center">
  <img src = "https://github.com/Black-Forest-Formula-Team/bfft_formula-student_driverless/blob/main/demo/view-rosgraph.gif" width=1000>
</p>