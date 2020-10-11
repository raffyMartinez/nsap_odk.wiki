Kobotoolbox.org is a site that offers a set of open-source tools that makes it easy for anyone to collect data in challenging situations. For the needs of NSAP, Kobotoolbox offers the following:

|Feature|Description|
|---|---|
|1. Create a cloud-based database where fish landing data encoded into e-forms using Android devices are submitted|Kobotooobox has a form designer where elements of the form are dragged into the form's surface. However, forms are best created using [XLSForm](http://xlsform.org/en/).  When a form is defined, a matching database is created that matches the fields that are found in the forms|
|2. Download forms and associated files into Android devices|After a form is defined, it becomes available for installing into a personal computer or an Android powered device. In the Android app, a selection of forms that you can download from Kobotoolbox are shown on the device|
|3. Adds users that can interact with the database (submit data, view data, download data, edit data, and validate data)|Each database or project has a [page to manage users and user permissions](https://support.kobotoolbox.org/managing-projects.html)|
|4. Provides APIs that allow computers to communicate to the database |APIs make it very easy to download data in manageable chunks. Without APIs, we have no choice but to download data as an Excel file. However, downloading data using Excel is very inefficient because we cannot leave out data already downloaded. In other words, in your second or third download, the Excel file will contain data already downloaded earlier|


### Adding users and managing user permissions
Click on the images on the table to see a bigger image.
|Step|Description|Image|
|---|---|---|
|1|Fill in registration form at [kf.kobotoolbox.org](https://kf.kobotoolbox.org/accounts/register/#/)<br><br>If you are registering multiple users, just use the same e-mail address for each user that is registered. However, make sure that user-names are unique|[![registration form](https://user-images.githubusercontent.com/32430299/95667433-a10f4880-0b98-11eb-9ce4-da23727d2ed7.jpg)](https://user-images.githubusercontent.com/32430299/95650294-56002180-0b15-11eb-9b88-33b32cfa4fe4.jpg)|
|2|Open your project page and select the form that you want to add users. Click on the Sharing icon|[![project page and share icon](https://user-images.githubusercontent.com/32430299/95667432-a076b200-0b98-11eb-9480-b0391ff446eb.jpg)](https://user-images.githubusercontent.com/32430299/95650488-96ac6a80-0b16-11eb-9e82-0b86dfa5157d.jpg)|
|3|Click on the Add user button. You may need to scroll down to see the button|[![add user button](https://user-images.githubusercontent.com/32430299/95667430-9f458500-0b98-11eb-84f8-eaf588a6bde0.jpg)](https://user-images.githubusercontent.com/32430299/95668123-2ba87580-0ba2-11eb-81c4-d0d4c56141f5.jpg)|
|4.|Fill up the user name and select permissions<br><br>For a user to be able to submit encoded landing data to the website, the user must be granted the **Add submissions** permissions. Do not grant other permissions unless the user needs them. For enumerators on the field, the **Add submissions** grant is all that they need<br><br> This [page gives an overview on permissions](https://support.kobotoolbox.org/managing_permissions.html#setting-project-specific-user-permissions)|[![add user and permissions](https://user-images.githubusercontent.com/32430299/95667429-9e145800-0b98-11eb-9fa4-95af6bdb38e1.jpg)](https://user-images.githubusercontent.com/32430299/95668124-2d723900-0ba2-11eb-9e9a-9c1164869849.jpg)|


### Downloading the e-form definition file
As mentioned earlier, the e-forms that you open in ODK-Collect in Android are best created or designed using [XLSForm](http://xlsform.org/en/). It is a standard the uses an excel spreadsheet to design simple to complex forms. You can get a copy of the xlsform that is used by Kobotoolbox. Just follow these steps.
1. Select a project or form and then click on the 3-dot icon.<br><br>
![more actions](https://user-images.githubusercontent.com/32430299/95668245-da998100-0ba3-11eb-826b-fd243a362e4f.jpg)4
<br><br>
2. From the menu, click on Download XLS.<br><br>
![download xls](https://user-images.githubusercontent.com/32430299/95668244-d8cfbd80-0ba3-11eb-9192-a0bd877ffe1d.jpg)


