## Data Visualization

Recording data is an important part of this project, but to provide real value to the racing team in the future, visualizing this incoming data is key.

The requirement is to use a powerful but user-friendly tool so that the following students can easily understand, use, edit and continue the visualization. Therefore, we decided to use **Tableau** ([Link](https://www.tableau.com/de-de)). 
Tableau is a visual analytics platform that facilitates the creation of interactive visual data in the form of charts, dashboards, or stories. These visualizations make it easy for non-technical analysts and end-users to transform data into understandable, interactive graphics.
In our case, it is also important to filter out exactly the data that is relevant for the race team from the large amounts of data and to visualize it in such a way that insights and conclusions can be drawn from it.

### Displayed Data (so far)

* Acceleration in X, Y, Z
* Rate angular velocity in X, Y, Z
* Unknown CAN IDs
* Location Map in Long, Lat


### Data Sources 

Wie bereits erwähnt, werden die CAN Daten bereits beim stoppen der aufzeichnung in CSV files umgewandelt. Es werden vier CSV files erstellt:

* imu-gps_data.csv (liefert GPS-Daten der IMU)
*imu-imu_data.csv (liefert restliche wichtige IMU-Daten wie Beschleunigungen und Drehraten)
*imu-status_errors.csv (liefert error bits der IMU zurück)
*can-unknown_ids.csv (liefert alle restlichen, über kann angeschlossenen sensoren über ihre CAN id zurück)



![tableau_data_csv](https://github.com/Black-Forest-Formula-Team/bfft_formula-student_driverless/blob/main/img/tableau_data_csv.png)

 
### Data Preprocessing

#### Importing and joining the Data 

After importing the data, the text file properties had to be manually adjusted once for each csv file. These were changed under the point "locale" from "German (Germany)" to "English (United States)", so that the correct column separator was taken over. To view the data in a context, they are linked by their UNIX timestamp as a full outer join. Likewise, the connection was set to "live".


![tableau_data_join](https://github.com/Black-Forest-Formula-Team/bfft_formula-student_driverless/blob/main/img/tableau_data_join.png)

#### Convert UNIX timestamp to UTC Datetime
Since Tableau cannot display UNIX Timestamp natively in milliseconds, some steps must be taken to display them in UTC Datetime.

1. Create calculating field "Time_calc_imu":
Converts ticks to the internal time format 'yyy-MM-dd HH:mm:ss' without milliseconds.

```
DATEPARSE ( "yyyy-MM-dd HH:mm:ss", STR(DATEADD('second',int([Time (imu-imu_data.csv)]),#1970-01-01#)) )
```

2. Create calculating field "Time_Milliseconds":
Takes the timestamp and extracts the milliseconds. 

```
TRIM( SPLIT( Str([Time (imu-imu_data.csv)]), ".", -1 ) )
```

3. Create calculating field "Total_Time_GPS"
Merges the time format and the milliseconds. 

```
DATEPARSE ( "yyyy-MM-dd HH:mm:ss.SSSSSSS", str([Time_calc_imu])+'.'+[Time_Milliseconds] )
```

You can see the last three columns added in the section 'data sources' in Tableau which should look like this for each CSV input now:

![tableau data source](https://github.com/Black-Forest-Formula-Team/bfft_formula-student_driverless/blob/main/img/tableau_data_calculated.png)

### Tableau Worksheets

In order to be able to build different dashboards for different interest groups later on, the individual data must be presented in worksheets.

For this purpose, the following worksheets were created with the data available so far:
* Location (shows the route driven on the basis of data points in a map)
* AccXYZ (Shows the acceleration over the recorded time period in the dimensions X,Y and Z)
* AngVelRateXYZ (Shows the angular velocity rate over the recorded time in the dimensions X,Y and Z)
* Unknown CAN IDs (Contains all other sensor values recorded via CAN over the recorded time period)

The pictures show the structure of the wokrsheets:

#### Location

![tableau_worksheet_location](https://github.com/Black-Forest-Formula-Team/bfft_formula-student_driverless/blob/main/img/tableau_worksheet_location.png)

#### AccXYZ

![tableau_worksheet_AccXYZ](https://github.com/Black-Forest-Formula-Team/bfft_formula-student_driverless/blob/main/img/tableau_worksheet_AccXYZ.png)

#### AngVelRateXYZ

![tableau_worksheet_AngVelRateXYZ](https://github.com/Black-Forest-Formula-Team/bfft_formula-student_driverless/blob/main/img/tableau_worksheet_AngVelRateXYZ.png)

#### Unknown CAN IDs

![tableau_worksheet_Unknown_CAN_IDs](https://github.com/Black-Forest-Formula-Team/bfft_formula-student_driverless/blob/main/img/tableau_worksheet_Unknown_CAN_IDs.png)

As you can see, the previously calculated UTC time values are entered in the column for the last three worksheets. In order to display these correctly, this must be changed to "Exact date" and the format for header and area must be set to user defined in the following manner:  `hh:mm:ss.000`, so that the UTC time values also contain the millisecond values.

### Tableau Dashboard

To give individual interest groups a quicker overall view of the data, the important values are combined in a dashboard. Below you can see this for the IMU data:

![tableau_BFFT_Dashboard](https://github.com/Black-Forest-Formula-Team/bfft_formula-student_driverless/blob/main/img/tableau_BFFT_Dashboard.png)
