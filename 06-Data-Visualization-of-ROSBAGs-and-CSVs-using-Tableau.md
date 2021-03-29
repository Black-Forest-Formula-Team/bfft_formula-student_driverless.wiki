## Data Visualization

Recording data is an important part of this project, but to provide real value to the racing team in the future, visualizing this incoming data is key.

The requirement is to use a powerful but user-friendly tool so that the following students can easily understand, use, edit and continue the visualization. Therefore, we decided to use **Tableau** (https://www.tableau.com/de-de). 
Tableau is a visual analytics platform that facilitates the creation of interactive visual data in the form of charts, dashboards, or stories. These visualizations make it easy for non-technical analysts and end-users to transform data into understandable, interactive graphics.
In our case, it is also important to filter out exactly the data that is relevant for the race team from the large amounts of data and to visualize it in such a way that insights and conclusions can be drawn from it.

### Displayed Data (so far)

* Acceleration in X, Y, Z
* Rate angular velocity in X, Y, Z
* Unknown CAN IDs
* Location Map in Long, Lat


### Data Sources 

As A
////// BILD datenjoin 
![tableau data source](https://github.com/Black-Forest-Formula-Team/bfft_formula-student_driverless/blob/main/img/tableau_data_source.png)

 
### Data Preprocessing
Since Tableau cannot display UNIX Timestamp natively in milliseconds, some steps must be taken to display them in UTC Datetime.

 

1. Create calculating field "Time_calc_imu":
Converts ticks to the internal time format 'yyy-MM-dd HH:mm:ss' without milliseconds.

```
DATEPARSE ( "yyyy-MM-dd HH:mm:ss", STR(DATEADD('second',int([Time (imu-imu_data.csv)]),#1970-01-01#)) )
```

2. Create calculating field "Time_Milliseconds
Takes the timestamp and extracts the milliseconds. 

```
TRIM( SPLIT( Str([Time (imu-imu_data.csv)]), ".", -1 ) )
```

3. Create calculating field "Time_Milliseconds
Merges the time format and the milliseconds. 

```
DATEPARSE ( "yyyy-MM-dd HH:mm:ss.SSSSSSS", str([Time_calc_imu])+'.'+[Time_Milliseconds] )
```

You can see the last three columns added in the section 'data sources' in Tableau which should look like this for each CSV input now:
![tableau_data_sources](https://github.com/Black-Forest-Formula-Team/bfft_formula-student_driverless/blob/main/img/tableau_data_sources.PNG)

### Tableau Worksheets

1.
2.
3.
4.


### Tableau Dashboard

