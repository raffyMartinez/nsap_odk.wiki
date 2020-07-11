This section of the electronic form deals with encoding the location of fishing ground using a system of 2x2 kilometer grids aka BINGO coordinates or Grid25 grid.

For an introducrion of this grid system, please refer to this [documentation page on Grid25](https://github.com/raffyMartinez/faddotnet/wiki/Grid25-fishing-ground-maps)

|#|Question|Description|Required|Constraint|Visibility condition|
|---|---|---|---|---|---|
|1|Include BINGO coordinates of fishing ground|A yes/no question|Yes|None|None|
|2|Major grid number|Enter the major grid number here|Yes|Expected response is numeric and must be in the vicinity of the selected FMA in the region|Yes to #1|
|3|Column name|Enter the column name|Yes|Expected response is a single letter from A to Y|Yes to #1|
|4|Row name|Enter the row name|Yes|Expected response is a number from 1 to 25|Yes to #1|

One of the csv files that is loaded into the media folder of the e-form is used for detecting whether or not a grid location is located inland. A prominent warning note is displayed whenever this happens.


Next section: [Measuring fishing effort](https://github.com/raffyMartinez/nsap_odk/wiki/Measuring-effort)