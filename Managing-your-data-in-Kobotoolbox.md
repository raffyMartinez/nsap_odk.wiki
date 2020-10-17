[Kobotoolbox.org](https://www.kobotoolbox.org/) is a site that offers a set of open-source tools that makes it easy for anyone to collect data in challenging situations. For the needs of NSAP, Kobotoolbox offers the following:

**Hint:** Ctrl-click on a link or image to see its contents on a separate tab.

|Feature|Description|
|---|---|
|1. Create a cloud-based database where fish landing data encoded into e-forms using Android devices are submitted|Kobotooobox has a form designer where elements of the form are dragged into the form's surface. However, forms are best created using [XLSForm](http://xlsform.org/en/).  After a form is defined, a matching database is created that matches the fields that are found in the forms|
|2. Download forms and associated files into Android devices|After a form is defined, it becomes available for installing into a personal computer or an Android powered device. In the Android app, a selection of forms that you can download from Kobotoolbox are shown on the device|
|3. Adds users that can interact with the database (submit data, view data, download data, edit data, and validate data)|Each database or project has a [page to manage users and user permissions](https://support.kobotoolbox.org/managing-projects.html)|
|4. Provides APIs that allow computers to communicate to the database |APIs make it very easy to download data in manageable chunks. Without APIs, we have no choice but to download data as an Excel file. However, downloading data using Excel is very inefficient because we cannot leave out data already downloaded. In other words, in your second or third download, the Excel file will contain data already downloaded earlier|


### Adding users and managing user permissions
The images can be clicked to see the its contents at a bigger size. Ctrl-click to open in a new page.
|Step|Description|Image|
|---|---|---|
|1|Register users that will be using the tablets. The user names and e-mail addresses will be used in ODK-APP. You have to fill up a registration form at [kf.kobotoolbox.org](https://kf.kobotoolbox.org/accounts/register/#/).<br><br>If you are registering multiple users, just use the same e-mail address for each user. However, make sure that user-names are unique|[![registration form](https://user-images.githubusercontent.com/32430299/95667433-a10f4880-0b98-11eb-9ce4-da23727d2ed7.jpg)](https://user-images.githubusercontent.com/32430299/95650294-56002180-0b15-11eb-9b88-33b32cfa4fe4.jpg)|
|2|[Setup ODK-Collect](https://github.com/raffyMartinez/nsap_odk/wiki/Setting-up-ODK-Collect-in-your-Android-device) in your Android device||
|3|Open your project page and select the form that you want to add users. Click on the Sharing icon|[![project page and share icon](https://user-images.githubusercontent.com/32430299/95667432-a076b200-0b98-11eb-9480-b0391ff446eb.jpg)](https://user-images.githubusercontent.com/32430299/95650488-96ac6a80-0b16-11eb-9e82-0b86dfa5157d.jpg)|
|4|Click on the Add user button. You may need to scroll down to see the button|[![add user button](https://user-images.githubusercontent.com/32430299/95667430-9f458500-0b98-11eb-84f8-eaf588a6bde0.jpg)](https://user-images.githubusercontent.com/32430299/95668123-2ba87580-0ba2-11eb-81c4-d0d4c56141f5.jpg)|
|5|Fill up the user name and select permissions<br><br>For a user to be able to submit encoded landing data to the website, the user must be granted the **Add submissions** permissions. Do not grant other permissions unless the user needs them. For enumerators on the field, the **Add submissions** grant is all that they need<br><br> This [page gives an overview on permissions](https://support.kobotoolbox.org/managing_permissions.html#setting-project-specific-user-permissions)|[![add user and permissions](https://user-images.githubusercontent.com/32430299/95667429-9e145800-0b98-11eb-9fa4-95af6bdb38e1.jpg)](https://user-images.githubusercontent.com/32430299/95668124-2d723900-0ba2-11eb-9e9a-9c1164869849.jpg)|


### Downloading the e-form definition file
As mentioned earlier, the e-forms that you open in ODK-Collect in Android are best created or designed using [XLSForm](http://xlsform.org/en/). It is a standard the uses an excel spreadsheet to design simple to complex forms. You can get a copy of the xlsform that is used by Kobotoolbox. Just follow these steps.
1. Select a project or form and then click on the 3-dot icon.<br><br>
[![more actions](https://user-images.githubusercontent.com/32430299/95668532-dbccad00-0ba7-11eb-8e27-8cc10c795f20.jpg)](https://user-images.githubusercontent.com/32430299/95668245-da998100-0ba3-11eb-826b-fd243a362e4f.jpg)
<br><br>
2. From the menu, click on Download XLS.<br><br>
[![download xls](https://user-images.githubusercontent.com/32430299/95668531-da02e980-0ba7-11eb-8a9d-0a0a2af60efb.jpg)](https://user-images.githubusercontent.com/32430299/95668244-d8cfbd80-0ba3-11eb-9192-a0bd877ffe1d.jpg)
<br><br>

### Upload CSV Files and related media
One type of question that is widely used in ODJK-Collect is the [select type question](https://docs.getodk.org/form-question-types/#select-widgets) where an example, displaying a selection of fishing gears, is shown below<br>

[![choices in ODK-collect_tn](https://user-images.githubusercontent.com/32430299/96312026-5761aa80-103d-11eb-9191-5cf74b97ed24.jpg)](https://user-images.githubusercontent.com/32430299/96311933-22edee80-103d-11eb-8436-8ae92c1807b1.jpg)

ODK-Collect gets the choices from CSV files that are downloaded into your device. To make these files available for downloading, you first upload them to the kobotoolbox server. 

Here is how it is done.

1. Click on the project that contains the database<br><br>
[![click on project name](https://user-images.githubusercontent.com/32430299/95668478-2ac61280-0ba7-11eb-8267-51e299a869e2.jpg)](https://user-images.githubusercontent.com/32430299/95668452-c905a880-0ba6-11eb-8429-702e4b4b629f.jpg)

2. Click on Settings, then Media. The list of files that you see will be downloaded to Android devices that use ODK-Collect. If you want to know more about these files, the wiki has a page that discusses the [CSV files used by the NSAP catch monitoring form](https://github.com/raffyMartinez/nsap_odk/wiki/CSV-files-used-by-the-NSAP-catch-monitoring-form).<br>

[![project media files_tn](https://user-images.githubusercontent.com/32430299/96312582-7876cb00-103e-11eb-9a75-83c16e45f96d.jpg)](https://user-images.githubusercontent.com/32430299/96312541-639a3780-103e-11eb-874d-78c40d640596.jpg)<br>

3. There are three options for managing files in the server<br>
* Upload file - you can upload a file that is in your computer or you can select a file that is online<br>
To upload a file saved in your computer, select Media upload<br><br>
<img src="https://user-images.githubusercontent.com/32430299/96320458-081f7800-1045-11eb-942f-16e2f865b7ee.jpg" alt="Upload file from computer" width="400"><br><br>
To upload a file that is aldready online, select Media URL<br><br>
<img src="https://user-images.githubusercontent.com/32430299/96320456-0655b480-1045-11eb-997b-8864f9eefe55.jpg" alt="" width="350"><br><br>
* Download file - click on the download icon
* Delete file  - click on the trash can icon<br>

To update an existing file, delete it then upload the replacement file. <br>**Important:** The replacement file should have the same file name as the original file or else the update will not work.

### Download data
While inside the project page of your Kobotoolbox database, you can download the data that was submitted by enumerators using their Android devices. Bear in mind the following limitations:
1. The data is contained in one excel file
2. All the data is downloaded. You have no choice in this.
3. You will download data that you might have already gotten from previous downloads. For example, in a previous download there were 100 submissions in the excel file. After 2 days, 20 submissions were made.  In your next download, you have no choice but to download 120 submissions. For a small dataset, this will not really matter but when it reaches thousands of submissions, this will become a hindrance

Use the helper application (NSAP-ODK Database Application) for a more flexible and much better way of downloading the data.
<br><br>
To download data that was submitted by users using their Android devices, follow these steps

1. Click on the project that contains the database<br><br>
[![click on project name](https://user-images.githubusercontent.com/32430299/95668478-2ac61280-0ba7-11eb-8267-51e299a869e2.jpg)](https://user-images.githubusercontent.com/32430299/95668452-c905a880-0ba6-11eb-8429-702e4b4b629f.jpg)
2. Click on the Downloads menu item<br><br>
[![click on downloads](https://user-images.githubusercontent.com/32430299/95668476-2863b880-0ba7-11eb-96b2-ad899090dd84.jpg)](https://user-images.githubusercontent.com/32430299/95668460-cefb8980-0ba6-11eb-8acc-6111803a60a5.jpg)
3. From the dropdown, select XLS (Legacy)<br><br>
[![click on xls legacy](https://user-images.githubusercontent.com/32430299/95668479-2b5ea900-0ba7-11eb-8d03-80020c9e0353.jpg)](https://user-images.githubusercontent.com/32430299/95668459-cdca5c80-0ba6-11eb-8659-c497f2e82efd.jpg)
4. Click on the New export button<br><br>
[![click on new export](https://user-images.githubusercontent.com/32430299/95668477-2994e580-0ba7-11eb-878b-7069eec1d422.jpg)](https://user-images.githubusercontent.com/32430299/95668458-cd31c600-0ba6-11eb-83cc-da56acf8c19d.jpg)
5. Wait for the excel file to finish<br><br>
[![wait pending download](https://user-images.githubusercontent.com/32430299/95668481-2c8fd600-0ba7-11eb-8dac-cfba64031045.jpg)](https://user-images.githubusercontent.com/32430299/95668457-cc992f80-0ba6-11eb-935d-632c8898a37e.jpg)
6. The download link is ready. <br><br>
[![download available](https://user-images.githubusercontent.com/32430299/95668480-2bf73f80-0ba7-11eb-82cf-fb4450801dc1.jpg)](https://user-images.githubusercontent.com/32430299/95668456-cc009900-0ba6-11eb-8cbe-610d65cfedb5.jpg)
