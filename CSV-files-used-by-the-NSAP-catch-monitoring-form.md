As you may have already realized, the electronic form for collecting fish landing data  relies on csv files for important information on fishing gears, fishing grounds, landing sites, enumerators, and species names. All these files are located inside the media folder that accompanies each e-form.

The content of the csv files are read by ODK collect and are saved in the app's internal database. 

So every time you see a list of landing sites, fishing grounds, vessels and scientific names, these are all coming from the csv files that are located in the media folder of the e-form.

The table below lists the csv files that are used by the app, and their description
|#|csv file name|description|
|---|---|---|
|1|effort_spec_select.csv|Contains the effort specifications for a fishing operation that will be listed in the e-form|
|2|effortspec.csv|Contains the full name of the effort specification and the type of data it is expected to contain.<br><br>I-numeric integer values. Used when expected response are whole numbers (e.g. number of fishers, number of hooks)<br>D-numeric decimal values. Used when expected response are fractional numbers (e.g. depth of net, number of hours fishing) <br>T-text values (e.g. type of bait used) <br>B-boolean (yes/no) values. Used for Yes/No responses (e.g. Is the vessel equipped with sonar?) <br>U-undefined value|
|3|enumerator_select.csv|contains the names of enumerators by region|
|4|fg_select.csv|contains the name of fishing grounds by FMA, by region|
|5|fish_species.csv|Contains species names of fish. It also contains the maximum length and the length type of the fish.|
|6|fma_select.csv|Contains the FMA found in a region|
|7|gear.csv|Contains the full name of fishing gears|
|8|gear_select.csv|Contains the gears used in a region|
|9|gps_select.csv|Contains the GPS that are used in a region|
|10|ls_select.csv|Contains the names of landing sites that are found in a fishing ground of an FMA in a region|
|11|not_fish_species.csv|contains the names of invertebrates, maximum size and size type|
|12|size_measure.csv|Contains the complete name of size types/length types of species|
|13|regionFMA_fmaID.csv|Contains FMA ID numbers of all FMAs used in the e-form|
|14|vessel_name_commercial.csv|Contains names of commercial fishing vessels in a region|
|15|vessel_name_municipal.csv|Contains names of municipal fishing vessels in a region|
|16|itemsets.csv|Alternative option<br><br>If the respository of submitted data is an ODK Aggergate server, then csv files 1, 3, 4, 6, 8, 9 and 10 are combined inside this file |
|17|majorgrid_fma_50N.csv<br>majorgrid_fma_51N.csv|These files contains a list of major grid numbers that are found in an FMA|
|18|inlandgrids50N.csv<br>inlandgrids51N.csv|Thses files contains a list of 2x2 km grid locations that are located inland. The file inlandgrids51N.csv could become potentially large depending on the number of NSAP regions included in the e-form|

Next section: [How are the csv files created]()
