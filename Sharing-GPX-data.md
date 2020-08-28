We will utilize shared folders in the cloud for saving data downloaded from GPS units. Some well known shared folders are those from Dropbox, Google Drive, or Microsoft OneDrive.

Downloaded waypoint and track data from GPS are saved as [GPX files](https://en.wikipedia.org/wiki/GPS_Exchange_Format). These are plain text files that describe tracks and waypoint.

### Tracks
Tracks are lines and lines are just points connected to each other. In GPX, a track is described as<br><br>
`Track name: 001`<br>
&nbsp; &nbsp;`Point`<br>
&nbsp; &nbsp;&nbsp; &nbsp;`Lon:123.23421 Lat:12.2342`<br>
&nbsp; &nbsp;&nbsp; &nbsp;`Time:Oct-10-2020 12:31:24`<br>
&nbsp; &nbsp;`Point`<br>
&nbsp; &nbsp;&nbsp; &nbsp;`Lon:123.23432 Lat:12.2312`<br>
&nbsp; &nbsp;&nbsp; &nbsp;`Time:Oct-10-2020 12:34:24`<br>
&nbsp; &nbsp;`Point`<br>
&nbsp; &nbsp;&nbsp; &nbsp;`Lon:123.23427 Lat:12.2301`<br>
&nbsp; &nbsp;&nbsp; &nbsp;`Time:Oct-10-2020 12:37:24`<br><br><br>

### Waypoints
A waypoint is a just a coordinate with a name and a timestamp indicating when that point was saved to the GPS. In GPX, a waypoint is described as<br><br>
&nbsp; &nbsp;`Point`<br>
&nbsp; &nbsp;&nbsp; &nbsp;`Name: 001`<br>
&nbsp; &nbsp;&nbsp; &nbsp;`Lon:123.23722 Lat:12.2389`<br>
&nbsp; &nbsp;&nbsp; &nbsp;`Time:Sep-02-2020 03:31:24`<br><br><br>

There can be more than one waypoint saved in a GPX file<br>
&nbsp; &nbsp;`Point`<br>
&nbsp; &nbsp;&nbsp; &nbsp;`Name: 004`<br>
&nbsp; &nbsp;&nbsp; &nbsp;`Lon:123.23421 Lat:12.2342`<br>
&nbsp; &nbsp;&nbsp; &nbsp;`Time:Oct-04-2020 12:31:24`<br>
&nbsp; &nbsp;`Point`<br>
&nbsp; &nbsp;&nbsp; &nbsp;`Name: Payaw`<br>
&nbsp; &nbsp;&nbsp; &nbsp;`Lon:123.23421 Lat:12.2342`<br>
&nbsp; &nbsp;&nbsp; &nbsp;`Time:Oct-14-2020 14:02:11`<br><br><br>

Waypoint names are alpha-numeric but the default name is always numeric.

### Folder structure
The folder structure could look similar to the following examples.
#### Example 1
`Parent folder`<br>
&nbsp; &nbsp; &nbsp;`|--Bisugo`<br>
&nbsp; &nbsp; &nbsp;`|--Pasayan`<br>
&nbsp; &nbsp; &nbsp;`|--Lagaw`<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; `|--Lagaw Sep-04-2020.gpx`<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; `|--Lagaw Sep-06-2020.gpx`<br>
&nbsp; &nbsp; &nbsp;`|--Lambay`<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; `|--Sep-2020`<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; `|--Oct-2020`<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; `|--Lambay Oct-01-2020.gpx`<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; `|--Lambay Oct-03-2020.gpx`<br><br>

#### Example 2
`Parent folder`<br>
&nbsp; &nbsp; &nbsp;`|--September 05 2020`<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; `|--Lagaw Sep-05-2020.gpx`<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; `|--Pasayan Sep-05-2020.gpx`<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; `|--Bisugo Sep-05-2020.gpx`<br>
&nbsp; &nbsp; &nbsp;`|--September 06 2020`<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; `|--Bolinao Sep-06-2020.gpx`<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; `|--Pansat Sep-06-2020.gpx`<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; `|--Danggit Sep-06-2020.gpx`<br>

#### Naming convention of the downloaded file
All downloaded files should be renamed so that it contains the name of the GPS and the date of download.<br>
**Example** `Lambay Oct-01-2020.gpx`.<br>

#### Assigning names to GPS units
As proposed, we will be working with 40 fishers, with each fisher assigned a GPS unit. So this means that in the life of the project, we will be dealing with 40 similar GPS units. To easily identify one unit from the other, we will name each unit with familiar labels such as local names of fishes or anything relatable to fishers.

A good technique would be to use Leukoplast bandages as labeling strips because these are waterproof and have been proven in the field many times.

### Schdeuling downloads
We should prevent a situation where someone will download on the same day data from these 40 units. So it will be a good idea to have a schedule where daily downloads happen so that the number of units to manage per day will not cause confusion. Five units daily is a fine number, so it means that a cycle where all 40 units are processed will take 8 days to complete. The memory or capacity of the SD card in each GPS unit is way capable of saving multiple GPX files. However, bear in mind that unpredictable loss of data do happen so we must consider these when creating a schedule. Ultimately, the scheduled number of units per day to process depends on whoever is assigned to the task.

### Renaming the SD card of the GPS
If possible, the SD card contained in each GPS unit should be renamed so that it is similar to the assigned name/label of the GPS unit. The idea is that when the SD card is opened in a computer, the name of the GPS is displayed instead of some generic name that was assigned to it at first.

### Caution
We should avoid a situation where we remove SD cards from more than one unit at the same time. MicroSD cards are by definition small and it is very easy to return them to the wrong unit. 
