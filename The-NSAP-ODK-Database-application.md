The NSAP-ODK application is a companion application for ODK-Collect for collecting fisheries landing data.

It has two main uses.
1. Generate CSV files that ODK-Collect will use for lookup data
2. Automating the download of submitted forms from the Kobotoolbox server.

What are lookup data?
This is best explained by looking at an actual ODK-Collect electronic form for collecting NSAP fish landing data. The example screenshot is from the first page of the app. Since this page is a long page, we will cut it into pieces and show each piece.

When we select an NSAP Region from the list, we are shown a list of enumerators assigned to the Region. We are also shown a list of FMAs that are part of the Region. After selecting an FMA, we are shown a list of fishing grounds and after that, a list of landing sites. Finally we are shown a list of fishing gears that are known to be used in the Region.

How many CSV files are used by ODK Collect?
ODK collect uses 19 csv files
|Description|file name|Use|Size|
|---|---|---|---|
|FMAs per region|fma_select.csv|Supplies names of FMAs in a Region|Small and fixed in size|
|Fishing grounds|fg_select.csv|Supplies names of fishing grounds in an FMA|Small and will rarely change|
|Enumerators|enumerator_select.csv|Supplies names of enumerators for a Region|Small but will change depending on employment status of enumerator|
|Landing sites|ls_select.csv|Supplies names of landing sites in a fishing ground|Small and will rarely change|
|Names of fishing gears|gear_select.csv|Supplies what fishin gears are used in a Region|Small and will rarely change|
|Municipal fishing vessels|vessel_name_municipal.csv|Supplies names of municipal fishing vessels in a region|Could become large|
|Commercial fishing vessels|vessel_name_commercial.csv|Supplies names of commercial fishing vessels in a region|Could become large|
|Names of fishing effort indicators|effortspec.csv|Supplies the actual name of a fishing indicator and its data type|Small and will rarely change|
|Fishing effort indicators for each gear listed in #5|effort_spec_select.csv|Supplies effort indicators for a fishing gear|Small and will rarely change|
|Fishing gears used per region|gear_select.csv|Supplies names of fishing gears used in a region|Small and will rarely change|
|Names of fishing gears|gear.csv|Supplies names of all fishing gears|Small and rarely changes|
||ID of inputted FMA|regionFMA_fmaID.csv||Provide ID code of selected FMA|Small and rarely changes|
|Names of GPS units|gps_select.csv|Supplies names of GPS|Small|
|Major grid numbers of UTM Zone 50N per FMA|majorgrid_fma_50N.csv|Used for verifying if inputted major grid number is found in an FMA|Medium sized list|
|Major grid numbers of UTM Zone 51N per FMA|majorgrid_fma_51N.csv|Used for verifying if inputted major grid number is found in an FMA|Medium size list|
|Inland minor grids of UTM Zone 50N|inlandgrids50N.csv|Used for verifying if inputted fishing grid name is not located inland|Long list of more than a thousand items|
|Inland minor grids of UTM Zone 51N|inlandgrids51N.csv|Used for verifying if inputted fishing grid name is not located inland|A much longer list of more than a thousand items|
|Fish species names|fish_species.csv|Provide species names of fish, max length, and length type|A list of more than 3000 species|
|Invertebrate species names|not_fish_species.csv|Provide species names of invertebreates|Short list of species names|
|Names of length types|size_measure.csv|Provide name of length type when inputting length values|Small list|

One CSV file will list only one type of data. For example, the landing site csv file will contain many landing sites.

The list of FMAs, fishing grounds, landing sites, and gears are all listed in the CSV files. If an item is not found in a CSV file, it will never be displayed in ODK collect.

A major fishing ground like Visayan Sea is shared by multiple regions. What does this imply in terms of content of CSV file? 
