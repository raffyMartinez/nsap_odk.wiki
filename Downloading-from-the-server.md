Data from the Kobotoolbox server can be conveniently downloaded in one file. We can choose to download it as an Excel file (xlsx) or as a JSON string (REST API). Here is how data is downloaded.

1. Click on Manage from the NSAP-Data menu.

When you download server data as an Excel file, you have no choice but to download the entire data set that is stored in the server. This is actually an acceptable option if you have fast internet connection and the number of records to download does not reach to the thousands.

A more flexible option is to download the data using REST API. Unlike the Excel download which produces an actual file that you can open, the results of a REST API download is handled by the database and is never available to the user as a file.

Lets look at the flexibility of a JSON download.
1. You have 4 download options which can be further modified by a user. These options are<br>

* Download the entire dataset stored on the server<br>
<img src="https://user-images.githubusercontent.com/32430299/91557021-47471c00-e966-11ea-9c9e-ec118701b7b0.jpg" alt="Download all option" width="400"><br><br><br>
* Download only dataset that are not downloaded to your database<br>
<img src="https://user-images.githubusercontent.com/32430299/91557019-46ae8580-e966-11ea-9886-7e6bac6ed8db.jpg" alt="Get records not downloaded option" width="400"><br><br><br>
* Download a dataset that was sampled within a range of dates<br>
<img src="https://user-images.githubusercontent.com/32430299/91557015-457d5880-e966-11ea-930f-e00f372fd3b5.jpg" alt="Download records sampled within a date range" width="400"><br><br><br>
* Download a dataset sampled from a starting date and limiting the number of records to return<br>
<img src="https://user-images.githubusercontent.com/32430299/91557011-44e4c200-e966-11ea-947d-c31f2054d749.jpg" alt="Download from a date with limit to number of records to return option" width="400"><br><br>

2. You can modify the results returned by:
* Specifying only those records by user name<br>
<img src="https://user-images.githubusercontent.com/32430299/91557006-43b39500-e966-11ea-8268-0ebe895f4699.jpg" alt="Download only those from specified user option" width="400"><br><br><br>
* Specifying only those records that used GPS tracking.<br>
<img src="https://user-images.githubusercontent.com/32430299/91556999-41e9d180-e966-11ea-95e6-f6e5bab7fb2a.jpg" alt="Download only tracked operations option" widht="400"><br><br>
