This electronic form will open in ODK Collect. ODK Collect is an app that will run in any android powered device like tablets and smartphones.

For a thorough introduction to the ODK app, how it is used and setup, there is no better source than the official documentation which can be accessed here: [ODK Collect official documentation](https://docs.getodk.org/collect-intro)

**Getting ODK Collect**
1. With your Android powered tablet or smartphone, go to Google Play store. Search for ODK Collect. Install it into your device.

2. Connect your phone to computer using USB cable.

3. You should already have a copy of the the set of files used in creating the electronic form with you. If you have a zipped file, unzip it first in your computer. These are the files that you should have. If you do not have the installation files, you can read here in [how to get the form definition xml file and associated lookup csv files](https://github.com/raffyMartinez/nsap_odk/wiki/Getting-the-electronic-form-xml-file-and-lookup-data)

<img src="https://user-images.githubusercontent.com/32430299/85667869-a2535d00-b6f0-11ea-909c-caf30409cbec.jpg" width="500">


You should have one xml file, 17 csv files (or less if you select to download the version for ODK Aggregate serve), and one graphic (png) file.

ODK Collect will use the xml file as instructions in building the electronic form using ODK collect.

The seven csv files are data tables. CSV stands for comma separated values and structurally, they are not different from an Excel spreadsheet or a database table. CSV files are also simple text files. You can use notepad, for example, to view the contents of the file. 

The png file is the logo of the form which you will see once it is opened in ODK collect.

4. Using file explorer in your computer, navigate to the ODK folder in your Android device.

<img src="https://user-images.githubusercontent.com/32430299/85670437-7ab1c400-b6f3-11ea-961e-a68a6ff48529.jpg" width="500">


5. Copy the xml file to the forms folder. Take note that the filename of this file is **Catch and Effort.xml**

6. Open the forms folder and create  a new folder. The folder should be named after the xml file that you have plus "-media" appended to it. So in our case, name the folder **Catch and Effort-media**. Take note that there is no space between "Catch and Effort" and "-media".

7. Copy the rest of the files (seven csv and one png) into the this media folder. Afterwards, the folder should look similar to the one shown below

<img src="https://user-images.githubusercontent.com/32430299/85680979-64a90100-b6fd-11ea-845c-00ad3f51db32.jpg" width="500"><br><br><br>
8. We're done! The next step is to [open the electronic form.](https://github.com/raffyMartinez/nsap_odk/wiki/Opening-the-form-in-ODK-collect)