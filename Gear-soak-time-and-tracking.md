This section discusses soak time of gear and tracking fishing activity.

Soak time is an indicator of the length of time of actual fishing activity.  Generally it is expressed as the amount of time the gear is immersed or submerged in the water. However for some gears that use light to bring the fish in a position where they can be easily caught, soak time for the gear that actually catches the fish could be a brief time interval. The time spent using lights to lure fish and concentrate them in one spot could take hours. So this should be factored in when computing for soak time.

The user interface for this part of the form is divided into several pages.

Relevance condition determines if a question is displayed on the form or not. In question # 2 for example, the relevance condition is "Yes to # 1". This means that question # 2 is only shown if you answered Yes to question # 1.

|Page|Question|Description|Relevance condition|Constraint|Required|
|---|---|---|---|---|---|
|1|Include gear soak time|A selection of 2 choices between Yes or No<br><br>If you answer No to this question, you will proceed to the next section of the form on measuring fishing effort|none|none|Yes|
|2|Include vessel tracking|You have to select between Yes or No|Yes to # 1|None|Yes|
|3|GPS used|You have to select one GPS unit whose assigned names are shown on the list|Yes to # 2|None|Yes|
|4|Date and time departed from landing site|Provide date and time departed from landing site|Yes to # 2|Must be a date before sampling date|Yes|
|5|Date and time arrived back to landing site|Provide date and time of arrival at landing site|Yes to # 2|Must be after date and time of departure from landing site but before time of sampling|Yes|

The next questions belong to a repeating set. A fisher could do multiple hauls using his gear in one fishing trip. Likewise, a fisher may have multiple gears with him (e.g. fish traps) and he scatters them around his favorite fishing spot. So soak time is asked for each individual haul or for each individual gear. ODK collect will propmpt you if you want to Add "Setting and hauling of gear and waypoints".

|Page|Question|Description|Relevance condition|Constraint|Required|
|---|---|---|---|---|---|
|6|Time gear was set|Provide date and time when gear was immersed into the water <br><br>This question and the rest of the remaining questions belong to a repeating group. <br><br>You will get a message asking if you want to "Add 'Setting and hauling of gear and waypoints'". As long as your reply is to Add, then you will be asked to answer the same set of questions.|Yes to # 1|Must be after time of departure from landing site but before time of arrival back to the landing site|Yes|
|7|Waypoint at gear set|Provide waypoint name taken during setting of the fishing gear|Yes to # 1|None|Yes|
|8|Time gear was hauled|Provide date and time gear was taken out of the water|Yes to # 1|Must be after time of gear set but before time of arrival back at landing site|Yes|
|9|Waypoint at gear haul|Waypoint taken when gear was out of the water. Only relevant for active gears such as trawls, drift gill nets and other gears that move horizontally across the water|Yes to # 1|None|No|

Next section: [Measuring fishing effort](https://github.com/raffyMartinez/nsap_odk/wiki/Measuring-effort)