To avoid that all commands have to be executed manually one after another, they were included in bash scripts. 
Altogether four bashscripts with the following names were written:


1. [recordROSBAG.sh](https://github.com/Black-Forest-Formula-Team/bfft_scripts/blob/master/recordROSBAG.sh)
2. [rosbagToCSV.sh](https://github.com/Black-Forest-Formula-Team/bfft_scripts/blob/master/rosbagToCSV.sh)
3. [startROS.sh](https://github.com/Black-Forest-Formula-Team/bfft_scripts/blob/master/startROS.sh)
4. [stopROS.sh](https://github.com/Black-Forest-Formula-Team/bfft_scripts/blob/master/stopROS.sh)

***

### Respective task and code

**recordROSBAG.sh**

The Script starts recording of the .csv files

```
#! /bin/bash

## follow instructions to setup: https://linuxhandbook.com/run-shell-script/

echo 'Starting Recording of CSV File. Parameters need to be adjusted in launch file.'

cd /SSD_512/bagfiles && rosbag record -a 
#--pid=/tmp/rosbag_process.pid 
echo "Bash Script ROS END"
```

**rosbagToCSV.sh**

The Script starts the launch file for conversion of ROSBAG to CSV files 

```
#! /bin/bash

## follow instructions to setup: https://linuxhandbook.com/run-shell-script/

echo 'Starting launch file for conversion of ROSBAG to CSV files (one per topic). Parameters need to be adjusted in launch file.'

roslaunch bfft_data_conversion ROSBAG_to_CSV.launch
#wait $P1 $P2

echo "Bash Script ROS END"
```


**startROS**

The Script starts the ROS Core and launch file for the Data collection.

```
#! /bin/bash

## follow instructions to setup: https://linuxhandbook.com/run-shell-script/

echo 'Starting ROS Core and launch file for Data collection!'

roslaunch --pid=/tmp/myroslaunch.pid bfft_can_bus_msgs_to_ros_topic Start_Data_Collection.launch &
P1=$!
cd /SSD_512/bagfiles && rosbag record -a &
P2=$!
wait $P1 $P2

echo "Bash Script ROS END"
```

**stopROS**

The Script ends all ROS-related processes, including the recording.

```
#!/bin/bash

echo 'Stop all ROS-related stuff including ROSBAG recordings!'

rosnode list | grep record* | xargs rosnode kill

kill -INT `cat /tmp/myroslaunch.pid` 

echo "Bash Script ROS END"

## http://ros-users.122217.n3.nabble.com/Kill-all-running-ros-processes-td763356.html
```
In order to make the scripts executable, the permissions must be adjusted. this is done via:

`chmod a+x path/filename.sh`

BFFT Scripts


<p align="center">
  <img src = "https://github.com/Black-Forest-Formula-Team/bfft_formula-student_driverless/blob/main/demo/start-ROS-script.gif" width=1000>
</p>