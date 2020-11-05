The USAID-FishRight Program's vessel tracking project for blue swimming crab (BSC) fisheries will involve 20 partner fishers agreeing to have their fishing operations tracked with GPS. The following data will be collected:
* Track of fishing operations consisting of points sampled while the fishing vessel is conducting fishing operations. The sampled points represent location of the vessel at a given time. The track of a fishing operation will consist of many location (i.e. xy coordinates) and time values.
* Waypoints representing when and where notable events happened. Waypoints are represented by a point location and the time when the location was acquired. Example of events whose waypoints are determined include setting of gear and hauling of gear.

The purpose of the GPX Manager Application is to make it easy for the site coordinator to collect waypoint and track data from 20 GPS units. GPX Manager will eliminate manual downloading of data thus minimize errors. The site coordinator's tasks when it comes to managing GPS data are discussed below.

### Task list
|Task|Description|
|---|---|
|1.|[Setting up the application](https://github.com/raffyMartinez/nsap_odk/wiki/GPX-Manager-Application#setting-up-the-application).The application has to be setup before it can be used. This task will be done once.|
|2.|[Enrolling many GPS units](https://github.com/raffyMartinez/nsap_odk/wiki/GPX-Manager-Application#enrolling-a-gps-unit) into GPX Manager so that the device ID and friendly names of the units are saved into the database. This will be done once for each GPS.|
|3.|[Encoding what has been written in the logbooks](https://github.com/raffyMartinez/nsap_odk/wiki/GPX-Manager-Application#encoding-logbook-data-into-the-database) into the GPX Manager. <br><br>This will consist of two repetitive sub-tasks<br>1. [Encoding trips](https://github.com/raffyMartinez/nsap_odk/wiki/GPX-Manager-Application#adding-a-trip)<br>2. [Encoding waypoints for each trip](https://github.com/raffyMartinez/nsap_odk/wiki/GPX-Manager-Application#adding-waypoints-to-a-trip)<br><br>|
|4.|Reviewing what has been encoded into the database|

### Tasks that the software does for you
1. Backup files - GPX data that are found in the GPS will be saved to the database every time a GPS is ejected (via Eject USB Drive) or when the applicatrion closes.

### Logbook
The logbook will contain a record of the details of a fishing operation. It will contain the name of the fisher/boat operator, name of fishing vessel, fishing gear used, name of GPS used for tracking, and a table of waypoints representing location and time of gear setting and hauling.<br><br>
[![logbook page_tn](https://user-images.githubusercontent.com/32430299/96075927-bbba2800-0ede-11eb-9c40-d043ddf4e578.jpg)](https://user-images.githubusercontent.com/32430299/96075859-90cfd400-0ede-11eb-8de8-1c13d9c3d609.jpg)<br>

### USB hub
Due to the number of GPS devices that will be connected to the computer daily, it is recommended to use a 4-slot USB extension in order to minimize mechanical wear and tear of the computer's USB port.<br>
![4 port USB](https://user-images.githubusercontent.com/32430299/96517831-3cd93c80-129c-11eb-8788-cec4ba74f2b6.jpg)

### Labeled GPS units
All GPS units that will used for vessel tracking should be clearly labelled with a friendly name. The names can be anything as long as the label makes one unit easily recognized from another. A useful DIY label material is Leukoplast tape<br>
![leukoplast](https://user-images.githubusercontent.com/32430299/96517489-99882780-129b-11eb-90c9-9b422ff391e6.jpg)

### Database
GPX Manager Application contains a database with the following tables<br>
[![schema_tn](https://user-images.githubusercontent.com/32430299/96834664-f4c14200-1474-11eb-878f-0b3348f8105e.jpg)](https://user-images.githubusercontent.com/32430299/96834667-f68b0580-1474-11eb-91c4-45b5f9cfe670.jpg)<br>
|Table name|description|
|---|---|
|devices|Stores data for GPS that are enrolled in the system|
|gear|Stores code and names of fishing gears|
|trips|Stores data for a fishing trip|
|trip_waypoints|Stores waypoint data for each trip|
|device_gpx|Stores the text of a GPX file<br><br>This table holds backup copies of GPX files that are found in GPS devices|


## Getting a copy of the installer
Get a copy of the installer for GPX Manager which is available as a [downloaded from Google Drive](https://drive.google.com/file/d/1qp9oHpRjc_vKPiG0DsTrZsNQjauUlir-/view?usp=sharing). The file that you will download is a zip file so before you can install the software, you have to unzip the contents of the file.

## Install GPX Manager
The application is installed following the usual procedures in setting up Windows software. To make it easy for the user to locate the database, it is recommended that the installation folder is close to the root folder thus avoiding a long path to the database. When the installer asks where to setup the software, it is recommended to install it in **c:\GPX Manager**.

|Step|Description|Image|
|---|---|---|
|1|Unzip the file. You will get two files as a result<br><br>1. setup.exe<br>2. SetupGPX.msi|![setup files](https://user-images.githubusercontent.com/32430299/96835269-f2131c80-1475-11eb-83a2-323c0eec59e4.jpg)|
|2.|Double click on setup.exe||
|3.|First screen of installer|[![install gpx 1_tn](https://user-images.githubusercontent.com/32430299/96654583-3e733500-136e-11eb-8768-fa2110ba230a.jpg)](https://user-images.githubusercontent.com/32430299/96654594-429f5280-136e-11eb-9da6-c7125be709e9.jpg)|
|4.|This screen shows the default install location. **We will not accept this**|[![install gpx 2_tn](https://user-images.githubusercontent.com/32430299/96654582-3dda9e80-136e-11eb-8b05-5b03a1e7f1fe.jpg)](https://user-images.githubusercontent.com/32430299/96654590-4206bc00-136e-11eb-9423-a0e1bc1df7d6.jpg)|
|5.|We will change the install location to **c:\GPX Manager**|[![install gpx 3_tn](https://user-images.githubusercontent.com/32430299/96654572-3a471780-136e-11eb-886a-177b1eb0ce29.jpg)](https://user-images.githubusercontent.com/32430299/96654588-40d58f00-136e-11eb-972b-8fffe6413094.jpg)|
|6.|Continue by pressing the **Next** button|[![install gpx 4_tn](https://user-images.githubusercontent.com/32430299/96654578-3ca97180-136e-11eb-9f38-39869a808b34.jpg)](https://user-images.githubusercontent.com/32430299/96654586-403cf880-136e-11eb-974a-23d74095ed4b.jpg)|
|7.|Installation is finished|[![install gpx 5_tn](https://user-images.githubusercontent.com/32430299/96654580-3d420800-136e-11eb-906a-b8656c9a31b0.jpg)](https://user-images.githubusercontent.com/32430299/96654585-3fa46200-136e-11eb-95f9-e7e927b14314.jpg)|
|8.|Application is now available in the Start Menu|[![start menu icon_tn](https://user-images.githubusercontent.com/32430299/96655394-eccbaa00-136f-11eb-80e1-49ec5619678b.jpg)](https://user-images.githubusercontent.com/32430299/96655390-eb9a7d00-136f-11eb-8275-e048cdaf2acf.jpg)|

## Setting up the application
Setting up the application is required when the software is opened for the first time. Setup is available using **Edit -> Settings** menu. You will be asked to provide information regarding:<br>
1. GPX folder in computer - provide the folder where backup copies of GPX files will be saved.<br>
2. GPX folder in device - provide the folder in the device where GPX files are saved. For Garmin devices, the path is usually **Garmin\GPX**<br>
3. Path to backend database - provide the filename of the Access Database (MDB) where the application data are saved.<br>
4. Offset from GMT - all timestamps found in GPX files are in Greenwich Mean Time or GMT. The offset is equal to how many hours ahead or behind is the local time (where you are located) to GMT. Default value is +8 or 8.<br>


[![settings form_tn](https://user-images.githubusercontent.com/32430299/96517046-c5ef7400-129a-11eb-98cf-58c9391dbbae.jpg)](https://user-images.githubusercontent.com/32430299/96517051-c7b93780-129a-11eb-88f5-2c4eba72fbf8.jpg)

## Enrolling a GPS unit
Enrolling a GPS unit saves the friendly name and device ID of a GPS to the database. This will be done once for every GPS unit that is used. After a device is enrolled, it will show the folder of the device where the GPX data are saved. When a GPS is enrolled, it is now possible to encode trip data that are written in the logbook.

#### Procedure
1. Connect a GPS unit to the computer or to the extension USB-hub. Wait for the few seconds so that the computer can detect the device. From the **Edit** menu, click on **Scan USB storage**. When enrolling, connect only one device at a time to prevent confusion when encoding the GPS data into the database. 

2. Fill up the following fields:<br>

[![enroll gps_tn](https://user-images.githubusercontent.com/32430299/96077302-038e7e80-0ee2-11eb-98ce-21573fd98645.jpg)](https://user-images.githubusercontent.com/32430299/96077307-07ba9c00-0ee2-11eb-85b7-d37520add712.jpg)<br>

**Device name** - This is the friendly name that is assigned to the GPS<br>
**Device code** - A three-letter code derived from the device name<br>
**Brand** - Brand name of the GPS. If the brand dropdown is empty, double click on the dropdown to add an item to the list.<br> As our example shows, after double clicking on the dropdown, a new window shows up where we can enter a GPS brand **(1)**. Click on the OK button to save. The dropdown will now show the GPS brand **(2)**.<br><br>
[![adding gps brand_tn](https://user-images.githubusercontent.com/32430299/96947908-f7747380-1516-11eb-869c-30c39fc6e46b.jpg)](https://user-images.githubusercontent.com/32430299/96947911-f93e3700-1516-11eb-930d-103e637fb8ed.jpg)<br>

**Model** - Model name of the GPX. If the model dropdown is empty, double click on it to add a GPS model<br>Follow the same procedure when adding a GPS Brand<br>
**Folder** - Folder in the GPS where GPX files are saved. Double-click to navigate to the folder<br>
**Device ID** - This is detected by the software and is not editable by the user<br>

### Finding out GPS data saved in a device
When a GPS is enrolled, you can now see the files that contain GPX data that are saved in a GPS. Garmin GPS creates two types of GPX files. One type only 
contain waypoints and the other type only contain track data.<br>

Just click on the folder name that is shown below an enrolled device to see a table listing GPX files that are saved in the GPS.<br>

[![gpx files in folder_tn](https://user-images.githubusercontent.com/32430299/96077913-9845ac00-0ee3-11eb-83f8-89f7090be525.jpg)](https://user-images.githubusercontent.com/32430299/96077922-9e3b8d00-0ee3-11eb-8ec4-cadc59fdeff7.jpg)<br>

The table contains the following columns:<br>

[![gpx file table_tn](https://user-images.githubusercontent.com/32430299/96078174-320d5900-0ee4-11eb-92ae-83cceac3762f.jpg)](https://user-images.githubusercontent.com/32430299/96113817-4cacf580-0f17-11eb-8816-b2981838b0ca.jpg)<br>

**Filename** <br>
**Size** - GPX files are text files so this means that they have typically small file sizes and rarely go beyond 1 MB in size.<br>
**Date created** - this is the date when the file was created<br>
**Date modified** - this is the date when the file was modified. When this date and date of creation are the same, then this means that the content of the file hasn't changed.<br>
**Waypoint count**  - indicates how many waypoints are in the file. GPX track files created by Garmin GPS models will contain zero waypoints <br>
**Track count** - indicate how many tracks are in the file. GPX waypoint files made by Garmin GPS models will not have tracks. <br>
**Track points count** - indicate how many points are contained in the track <br>
**Track time span** - indicate the time span of the track expressed as hours and minutes. The timespan only includes the time period when the boat is moving.  <br>
**Track total length** - indicate total length of the track in kilometers <br>
**Date range** - indicate the starting date of the track and the ending date of the track <br><br><br>

## Encoding logbook data into the database

### Trips
When a GPS is enrolled, trips can be created that utilize a GPS for tracking.<br>

[![trip log UI_tn](https://user-images.githubusercontent.com/32430299/96076936-1fddeb80-0ee1-11eb-8899-ebd1aceca8c8.jpg)](https://user-images.githubusercontent.com/32430299/96076964-29675380-0ee1-11eb-9c02-4c89d164bba4.jpg)<br>

For each GPS, the **Trip log** can be clicked for viewing saved trips, adding, editing, or deleting trips.

#### Adding a trip
When you click on the **Add button**, a form will open to let you encode the details of a fishing trip. <br>
[![add fshing trip form_tn](https://user-images.githubusercontent.com/32430299/96094959-8f170800-0f00-11eb-90cc-b575310c3ca4.jpg)](https://user-images.githubusercontent.com/32430299/96094876-79a1de00-0f00-11eb-8f44-572b17f243dc.jpg)

As you can see, the data that you will encode in a trip are those that are written in the logbook. Just copy the logbook's content into this form.

**Name of operator** - enter the name of the operator<br>
**Name of fishing vessel** - enter the name of the fishing vessel<br>
**Gear used** - select from the dropdown list the gear that was used<br>
**Other fishing gear** - if the fishing gear name is not on the list, then type the name of the gear used here<br>
**Date and time of departure** - enter the date and time of departure<br>
**Date and time of arrival** - enter the date and time of arrival<br>
**Trip identifier** - this is a computer-generated numeric ID of the fishing trip<br>
**GPS used** - this is the GPS used in the trip<br>
**Summary** - shows summary information of the trip consisting of track length in kilometers, duration in hours, and number of points in the track<br>

##### Buttons
**Extract track** - this button extracts track data from the GPX file. It looks at the date of departure and date of arrival and extracts track points whose timestamps fall in between these two dates.

**OK** - click on the OK button to save to the database.<br>
**Cancel** - click to cancel the operation.<br>

#### Editing a trip
Double click a trip that is listed on the table or select a trip in the table and click on the **Edit** button.

### Trip waypoints
After a trip is created, then you can add waypoints to the trip.

#### Adding waypoints to a trip
Select any trip that is listed on the table and then click on the Add button.

[![add trip waypoint_tn](https://user-images.githubusercontent.com/32430299/96389915-a0a02e80-11e4-11eb-8eb5-e1b736e53254.jpg)](https://user-images.githubusercontent.com/32430299/96390464-608e7b00-11e7-11eb-8d2c-8b061a5b4457.jpg)


These are the items that you have to provide:<br>
**Waypoint name** - select the waypoint from the dropdown list. The waypoints listed are only those whose timestamps are in between date of departure and date of arrival of the fishing vessel.<br>
**Waypoint type** - from the dropdown list, select if it is taken during setting or hauling of the gear.<br>
**Timestamp** - the timestamp is generated from the waypoint selected.<br>
**Set number#** - enter what set the waypoint was taken from.<br>
**Trip ID** - this is the trip ID where the waypoint belongs.<br>
**ID** - this is a computer identifier.<br>

##### Buttons
**OK** - click on the OK button to save to the database.<br>
**Cancel** - click to cancel the operation.<br>

## Reviewing the data
To review what has been encoded into the database, use the **Edit -> Trip calendar** menu.

You will use a navigation tree that allows you to see trip and waypoint data in a calendar, or as a table.

|View|Image|
|---|---|
|Trip calendar|[![trip calendar_tn](https://user-images.githubusercontent.com/32430299/96668720-5bb7fb80-138e-11eb-9639-b68077deeb97.jpg)](https://user-images.githubusercontent.com/32430299/96668762-712d2580-138e-11eb-9087-8bfb1e806bb2.jpg)<br><br>If a day in the calendar is marked with an "x", you can double click on it to view the details|
|Trips by GPS|[![trips by gps_tn](https://user-images.githubusercontent.com/32430299/96668729-5f4b8280-138e-11eb-9ee5-961e7b12b8ee.jpg)](https://user-images.githubusercontent.com/32430299/96668735-61addc80-138e-11eb-9ca6-82bf7426c9d9.jpg)|



