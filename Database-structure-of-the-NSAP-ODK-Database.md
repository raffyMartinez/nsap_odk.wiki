The NSAP-ODK Database saves the data that it gets from KoboToolbox in an Access database (mdb). Since the software was developed using MVVM framework, it should not be difficult to replace the Access database with a more robust client-server database such as MySQL.

The structure of the database closely follows the model that was presented by NSAP Region-8.
<img src="https://user-images.githubusercontent.com/32430299/91811784-a22c8c00-ec62-11ea-9e0d-f34d96d4f6de.jpg" alt = "Database structure diagram" width="800">

Some  modifications were made to the design and are listed below.
1. Made effort a separate table
2. Added a table for saving soak time 
3. Added a table for saving fishing ground grid
4. Added a table for saving length, weight, sex and maturity stage
5. Added a table for saving length-frequency
6. Added a table for saving length-weight

#### dbo_LC_FG_sample_day
This table serves  as the sampling calendar for a landing site that sets what days are sampling days and what days are for rest

#### dbo_gear_unload
This table tells us what gears were landed on a sampling day. More importantly, it is where we save the number of boats that landed using a specific gear as well as an estimate of the total weight of catch from all fishing boats using a gear. On one sampling day, there could be one or many gears that are landed.

#### dbo_vessel_unload
This table is where the identity, weight of catch, time of sampling, and volume of catch in terms of boxes are saved for sampled vessels that are operating a certain type of gear. There could be one or many vessels operating a gear that are sampled.

#### dbo_gear_soak
This table saves the date and time of setting and hauling of a gear. If a fishing operation is tracked, the waypoints marking location and time of set and hauling of gear is saved in this table. A fishing operation may have one or many gear soak time records.

#### dbo_vessel_effort
This table saves from one to many effort specifications per fishing operation.

#### dbo_fg_grid
This table is where one to many fishing ground locations per operation are saved. Locations are expressed as 2x2 km grids.

#### dbo_vessel_catch
Catch composition and weight per species are saved in this table. A fishing operation may have one or many items in its catch composition.

#### dbo_catch_len_freq
Length frequency per species are saved in this table. A species may have one or multiple length frequency records.

#### dbo_catch_len_wt
Length-weight record per species are saved in this table. A species may have one or many len-wt records.

#### dbo_catch_len
This table stores length measurements of individuals of a species. There could be one or many length records.

#### dbo_catch_maturity
This table saves length, weight, sex, gonad maturity stavge, weight of gut content, and gut content category of individuals of a species. A species may have one or many maturity records.
