Data from the Kobotoolbox server can be conveniently downloaded in one file. We can choose to download it as an Excel file (xlsx) or via a query to the server's database using REST API. Here is how data is downloaded.

1. Click on **Manage** from the NSAP-Data menu.
<img src="https://user-images.githubusercontent.com/32430299/91619117-c700d500-e9be-11ea-8b87-eb8a58c744a7.jpg" alt="Manage menu item from the main window" width="200"><br><br>


2. Click on the **Download from server** menu item.
<img src="https://user-images.githubusercontent.com/32430299/91619113-c5371180-e9be-11ea-8700-454e8dbd4506.jpg" alt="Download from Kobo server menu" width="600"><br><br>


3. Enter your user name and password
<img src="https://user-images.githubusercontent.com/32430299/91619457-a71de100-e9bf-11ea-847f-d26204636566.jpg" alt="Provide user name and password" width="500"><br><br>


4. You will now see a summary of the forms that you have been given access to. 
<img src="https://user-images.githubusercontent.com/32430299/91619452-a6854a80-e9bf-11ea-81f1-c14a24cf4ac2.jpg" alt="Form summary with links for downloading data" width="500"><br><br>


5. You will also see a list of users for the selected form
<img src="https://user-images.githubusercontent.com/32430299/91619447-a4bb8700-e9bf-11ea-9d76-75742af4ce33.jpg" alt="List of users of the form" width="500"><br><br>


6. Click on the download link on the form that you are interested in.
<img src="https://user-images.githubusercontent.com/32430299/91619903-07615280-e9c1-11ea-906f-00e33e8723c0.jpg" alt="Link to download data from the server" width="100"><br><br>


7. Select whether to download data as an Excel file or if you want to use a database query.
<img src="https://user-images.githubusercontent.com/32430299/91620000-4e4f4800-e9c1-11ea-8e1b-0303de00e4f2.jpg" alt="Download options" width="400"><br><br><br><br>

When you download server data as an Excel file, you have no choice but to download the entire data set that is stored in the server. This is actually an acceptable option if you have fast internet connection and the number of records to download does not reach to the thousands.

A more flexible option is to download the data using a query to the server. Unlike the Excel download which produces an actual file that you can open, the results of a query download is handled by the database and is never available to the user as a file.

Lets look at the flexibility of a database query download.
1. You have 4 download options which can be further modified by a user. These options are<br>

* Get the entire dataset stored on the server<br><br>
<img src="https://user-images.githubusercontent.com/32430299/91566015-a06a7c00-e975-11ea-8969-20a73efbe2f2.jpg" alt="Download all option" width="400"><br><br><br>
* Get a dataset not downloaded to your database<br><br>
<img src="https://user-images.githubusercontent.com/32430299/91566027-a4969980-e975-11ea-87aa-dddb303aaa6c.jpg" alt="Get records not downloaded option" width="400"><br><br><br>
* Get a dataset that was sampled within a range of dates<br><br>
<img src="https://user-images.githubusercontent.com/32430299/91566034-a6605d00-e975-11ea-8406-23df19d7aef4.jpg" alt="Download records sampled within a date range" width="400"><br><br><br>
* Get a dataset sampled from a starting date and specifying the number of records to return<br><br>
<img src="https://user-images.githubusercontent.com/32430299/91566040-a82a2080-e975-11ea-8601-bb57a073359f.jpg" alt="Download from a date with limit to number of records to return option" width="400"><br><br>

2. You can modify the results returned by:
* Specifying only those records by user name<br><br>
<img src="https://user-images.githubusercontent.com/32430299/91566606-83827880-e976-11ea-81aa-ca298d507e2c.jpg" alt="Download only those from specified user option" width="400"><br><br><br>
* Specifying only those records that used GPS tracking.<br><br>
<img src="https://user-images.githubusercontent.com/32430299/91566377-2686c280-e976-11ea-8eba-384de7bf4ade.jpg" alt="Download only tracked operations option" width="400"><br><br>
