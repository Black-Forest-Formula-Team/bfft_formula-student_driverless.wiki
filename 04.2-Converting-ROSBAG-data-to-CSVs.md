To be able to display the data recorded in the ROSBAG we have to transform them into a readable format like CSV files or a Database. For performance reasons, the bagpy library is used to extract one CSV file per selected topic of the ROSBAG.

## By converting it manually
```roslaunch bfft_data_conversion ROSBAG_to_CSV.launch```

<p align="center">
  <img src = "https://github.com/Black-Forest-Formula-Team/bfft_formula-student_driverless/blob/main/demo/convert-ROSBAG-to-CSV.gif" width=1000>
</p>


## Using the bash script
```sh scripts/rosbagToCsv```
<p align="center">
  <img src = "https://github.com/Black-Forest-Formula-Team/bfft_formula-student_driverless/blob/main/demo/convert-ROSBAG-to-CSV-script.gif" width=1000>
</p>
