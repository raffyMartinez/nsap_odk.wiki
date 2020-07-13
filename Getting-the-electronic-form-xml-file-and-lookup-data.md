ODK collect creates an electronic form using the instructions contained in an XML file. 

Aside from the XML file, ODK collect relies on lookup data files for information on fishing gears, species, fishing vessels, and enumerators.

As of this writing, there are 2 ways to get your xml file that does not require any server and is free.

|Method|Description|Links|
|---|---|---|
|Google drive|Pros: Free, simple to setup <br> Cons: Slow upload of submissions, Google sheet has 5 million row limit|Discussed below on Google sheet stuff|
|kobotoolbox.org|Pros: Free, fast upload of data <br> Cons: Limit of 10,000 uploads/month, requires registration, setting up|Discussed below on kobotoolbox stuff|



## Google sheets stuff 
Both XML and csv files are available in one shared folder. In Google drive, please [get the shared folder using this link](https://drive.google.com/drive/folders/1vCSfC40qWVkbAhpX9pc82aMN4-7FIwIP?usp=sharing)

The version of the electronic form in the link is 6.10.89

**IMPORTANT** This page will always contain the latest version of the electronic form. If you want to check for updates, just go back to this page.

#### Downloading data from google drive
[Click on this link](https://docs.google.com/spreadsheets/d/e/2PACX-1vRR_tjDdal62BF1n56KeuVkEl5P13g5n4gy0S1j_pxwh92B4vOvC2QH1tl8sB_iRR-GIm0xylADYUFL/pub?output=xlsx) to download data from Google sheets

#### Setting up your own google sheets server for ODK Collect
This short [Youtube video](https://www.youtube.com/watch?v=GnXwGmhaI9U) is a nice introduction to how to setup your own google sheets server where you can upload data encoded using ODK collect

## Kobotoolbox stuff
Kobotoolbox.org offers a server where you can upload your xlsform definition file. From there, you can download electronic forms to your Android device. More importantly, kobotoolbox allows you to upload your data to their servers at a rate of 10,000 submissions per month. These services are all free but require you to register first.

For two reasons, it is strongly advised that anyone who wants to use the electronic form must have an account at kobotoolbox.org.
1. Fisheries data will become huge in no time and to avoid the 10,000 upload limit/month, each group of users must have its own account
2. You do not want your data mixed up with the data from other groups.

#### Overview of the steps for working with kobotoolbox
1. Register for a free account at [kf.kobotoolbox.org](https://kf.kobotoolbox.org/)
2. In ODK Collect, click on the Menu (three dots) and select General Settings.
3. Select Server
4. In Type, select ODK aggregate
5. In URL, input `https://kc.kobotoolbox.org/[user name of the form's creator]` so in this case it will be:<br> `https://kc.kobotoolbox.org/raf_martinez`
6. In Username input the username that you used when registering
7. In Password, input your password
8. Inside ODK collect, use the "Get blank forms" menu item to download the electronic form into your device

#### How to setup your own group of users for encoding fisheries landing
1. As mentioned earlier, it is preferable that groups of users (i.e. an NSAP region) setup their own account so that their data is separated from other regions.
2. Setup one admin account by creating one at kobotoolbox.org
3. Secure a copy of the file that is used to create the e-form. That file is an excel file that kobotoolbox will use to build the xml file that you will download to your Android device. Get the [xlsform file in this link]()
4. Upload the file into the admin account and deploy it. After deploying, upload the media files that the form will need (csv and logo file) Get the csv and logo files in this [Google drive shared folder](https://drive.google.com/drive/folders/1vCSfC40qWVkbAhpX9pc82aMN4-7FIwIP?usp=sharing)
5. For each user that you would like to have access to your form, tell them to follow steps 1 to 8 as described in [Overview of the steps for working with kobotoolbox](#how-to-setup-your-own-group-of-users-for-encoding-fisheries-landing)
6. Give access to each user to your form by following the [instructions in this page](https://support.kobotoolbox.org/managing_permissions.html)