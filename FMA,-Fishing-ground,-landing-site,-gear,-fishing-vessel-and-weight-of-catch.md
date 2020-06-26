The first page of the form is where the following are inputted:

Please refer to the following table for the questions that are being asked on this page, description of the question, and constraints. Constraints are checks to the question so that obviously wrong answers are not accepted. One example of a constraint is flagging as an error when entering a sampling date that is set in the future.

<br>Please be aware of cascading selects. When you select a region, you will be presented with a list of FMAs found in the region. If you change a region, the list of FMAs will change. Likewise, a list of fishing grounds will appear everytime an FMA is selected. Changing the selected FMA will also change the list of fishing grounds. Lastly, a list of landing sites will show up for every FMA selected and this list of landing sites will also change depending on the selected fishing ground.

ODK collect takes advantage of the virtual keyboard in your Android tablet or smartphone. If an expected value is numeric like weight of catch, you will use a numeric keypad. If the expected value is text, then you will be using a full keyboard. This feature of Android provides an automatic constraint whenever you have to use the keyboard to input data.

Required input are denoted with a red asterisk. You can only move to the next page if all required inputs are satisfied.

|#||Question|Description|Constraints|Required|
|---|---|---|---|---|
|1|Provide date and time of sampling|You will be using a calendar widget to enter the date part and a time spinner to enter the time of day. A long press on the hour or minute part enables you to type in the hour or minute instead of scrolling through the numbers.  This bug is not present in the previous version.|Any date in the future is not allowed|Yes|
|2|NSAP Region|A dropdown list allows you to select one region|none|Yes|
|3|Select enumerator from list|You are presented 2 choices<br>Yes - You will select one name from a list of enumerators in the region<br>No - You have to type the name of the enumerator|none|Yes|
|4|Provide name of enumerator|Provide the name of the enumerator by selecting from a list or by typing it|none|Yes|
|5|FMA|You will select from a list the FMA where the fish catch is from|none|Yes|
|6|Select fishing ground|You will select the fishing ground where the fish catch is from|none|Yes|
|7|Grid location of fishing ground|You will provide the BINGO coordinates of where the fish catch is from|Constraints not yet developed|No|
|8|Select landing site from list|You are presented 2 choices<br>Yes - You will select one name from a list of landing sites in the fishing grounds<br>No - You have to type the name of the landing site|none|Yes|
|9|Provide name of landing site|Provide name of landing site by selecting from a list or by typing it|none|Yes|
|10|Select gear from a list|You are presented 2 choices<br>Yes - You will select one name from a list of fishing gears in the region<br>No - You have to type the name of the fishing gear|none|Yes|
|11|Provide name of fishing gear|Provide name of fishing gear by selecting it from a list or by typing it in|none|Yes|
|12|Select vessel from a list|You are presented 2 choices<br>Yes - You will select one name from a list of fishing vessels in the region<br>No - You have to type the name of the fishing vessel|none|Yes|
|13|Select fisheries sector|You are presented 2 choices<br>Commercial fisheries<br>Municipal fisheries|none|Yes|
|14|Search for name or show all names|You are presented 2 choices<br>Search name of vessel-If you know the name of the vessel, you can type in at least two letters of the name, then you can select from a list of names<br>Show entire list of vessels-If you do not know the name of the vessel, you can use this option. Be aware that this list can be potentially long|none|Yes|
|15|Type in 2 or more letters of vessel name|If you selected the first option above, this is where you type in at least 2 consecutive letters of the fishing vessel's name|none|Yes|
|16|Provide name of fishing vessel|Provide name of fishing vessel by selecting from a list or by typing it|none|Yes|
|17|Number of boxes holding the catch||Must be numeric values greater than zero|No|
|18|Weight of catch|Weight of the landed catch in kilograms<br> **Note:** What to do when there is no catch is not yet incorporated in this form|Must be a numeric value greater than zero|Yes|
|19|Weight of sampled catch||||


**Bonus:** Anyone has a better name for this page?

Next section: [Gear soak time and tracking](https://github.com/raffyMartinez/nsap_odk/wiki/Gear-soak-time-and-tracking)