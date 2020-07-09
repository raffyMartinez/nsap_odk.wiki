As you may have already realized, the electronic form for collecting fish landing data  relies on csv files for important information on fishing gears, fishing grounds, landing sites, enumerators, and species names. All these files are located inside the media folder that accompanies each e-form.

These content of the csv files are read by ODK collect and are saved in the app's internal database. 

So every time you see a list of landing sites, fishing grounds, vessels and scientific names, these are all coming from the csv files that are located in the media folder of the e-form.

The table below lists the csv files that are used by the app, and their description
|csv file name|description|
|---|---|
|effort_spec_select.csv|Contains the effort specifications for all the gears that will be listed in the e-form|
|effortspec.csv|Contains the full name of the effort specification and the type of data it is expected to contain.<br><br>I-numeric integer values<br>D-numeric decimal values<br>T-text values<br>B-boolean (yes/no) values<br>U-undefined value|
|enumerator_select.csv|contains the names of enumerators by region|
|fg_select.csv|contains the name of fishing grounds by FMA, by region|
|fish_species.csv|Contains species names of fish. It also contains the maximum length and the length type of the fish.|
|fma_select.csv|Contains the FMA found in a region|
|gear.csv|Contains the full name of fishing gears|
|gear_select.csv|Contains the gears used in a region|
|gps_select.csv|Contains the GPS that are used in a region|
|ls_select.csv|Contains the names of landing sites that are found in a fishing ground of an FMA in a region|
|not_fish_species.csv|contains the names of invertebrates, maximum size and size type|
|size_measure.csv|Contains the complete name of size types/length types of species|
|vessel_name_commercial.csv|Contains names of commercial fishing vessels in a region|
|vessel_name_municipal.csv|Contains names of municipal fishing vessels in a region|

Next section: [How are the csv files created]()
