ROSBAGs as an internal data format is great to use for recording and playback reasons, more details can be found [here](https://wiki.ros.org/rosbag).

## Recording ROSBAGs
```rosbag record -a``` the ```-a``` flag  means record all topics. A selection of topics to include or exclude can be done as well.
<p align="center">
  <img src = "https://github.com/Black-Forest-Formula-Team/bfft_formula-student_driverless/blob/main/demo/start-ROSBAG-recording-manually.gif" width=1000>
</p>

## Play back ROSBAGs
```rosbag play -l someRosbagName.bag``` the ```-l``` flag lets the recording play in a foreever loop.
<p align="center">
  <img src = "https://github.com/Black-Forest-Formula-Team/bfft_formula-student_driverless/blob/main/demo/play-ROSBAG.gif" width=1000>
</p>