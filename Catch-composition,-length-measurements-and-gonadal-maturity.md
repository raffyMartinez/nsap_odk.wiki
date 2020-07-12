This is the last section of the form where data on catch composition, length measurements and gonadal maturity are inputted.

For catch composition, these are the species groups that are considered:

|Species group|Description|Taxonomic groups|Number of species|Source of list of species|
|---|---|---|---|---|
|Fish|All fishes belong to this group|Fish|3600+|Fishbase, especially this page on [Fishes of Philippines](https://www.fishbase.se/FieldGuide/CountryFieldGuideList.php?requesttimeout=9999&Country=608)|
|Invertebrates|All invertebrates like Crustaceans and Mollusks are included in this category|-&nbsp;Bivalve shells<br>-&nbsp;Cephalopods<br>-&nbsp;Crabs<br>-&nbsp;Gastropod shells<br>-&nbsp;Lobsters<br>-&nbsp;Sea cucumbers<br>-&nbsp;Shrimps|100+|FAO Species Identification Guide for Fishery Purposes, The Living Marine Resources of the Western Central Pacific <br><br>(see note below)|

Note:
Primary sources for invertebrates are:
1. [Volume 1: Seaweeds, corals, bivalves and gastropods](http://www.fao.org/3/w7191e/w7191e00.htm)
2. [Volume 2: Cephalopods, crustaceans, holothurians and sharks](http://www.fao.org/3/w7192e/w7192e00.htm)<br><br><br>



The table below contains the questions related to catch composition and length measurements.
|#|Question|Default answer|Description|Visibility condition|Constraints|Required|
|---|---|---|---|---|---|---|
|1|Include catch composition|Yes|Select Yes or No<br><br>Answering no takes you to the end of the form|none|none|yes|
|2|How are length measurements recorded|None|You will select among 4 options<br><br>-None<br>-Listing of lengths<br>-Length weight<br>-Length frequency|Yes to #1|none|yes|
|3|Are you including LW and gonadal maturity|No|Select Yes or No|Yes to #1|none|yes|


The next questions belong to a set that will be asked repeatedly depending on the number of species in your catch composition.
|#|Question|Default answer|Description|Visibility condition|Constraints|Required|
|---|---|---|---|---|---|---|
|4|Taxa|Fish|You will select one item from a list the taxonomic group of the species that you will be inputting|Yes to #1|none|yes|
|5|Select species name from a list?|Yes|Select Yes or No<br><br>Select yes if you want to enter a species name <br><br>Select no if you want to enter a local name, common name or if you don't know the complete species name but you know the genus|Yes to #1|None|Yes|
|6|Seach species name|none|You will type in the first 3 letters of the species names of fish|If you selected Fish in #4 and also selected Yes in #5|Must be at least 3 letters long|yes|
|7|Species|none|A list of species names where you have to select only one item<br><br>For fish, the list is detemined by what you typed in #5<br>For invertebrates, the list is determined by what you selected in #4|Yes to # 5|none|yes|
|8|Weight of species|none|Enter the weight of the species|Yes to # 1|Numeric value greater than zero|yes|
|9|Sample weight of the species|none|Enter the sampled weight of the species|Yes to # 1|Numeric value greater than zero|yes|

You will see on the end of this group of questions a status report. It tells you what the weight of the catch is and the running sum to species weight. If the sum of species weights is greater than weight of catch, you will see a red warning  saying that sum of catch composition weight is overweight.


The next set of questions are all related to length measurements. The number of questions in the set will depend on what you selected in question # 2.
Since we already know the taxonomic category of the species being measured, the form will prompt you for the appropriate length category. 
|Taxonomic category|Length types|Notes|
|---|---|---|
|Fish|Standard length<br>Total length<br>Fork length|The source of length types for all fish species initially is from Fishbase. Please be aware that in Fishbase, length types are not consistent for fish of the same genus. For example, of the 10 species in the _Sardinella_ genus, 8 species have a length type of standard length, while 2 species _S. gibbosa_ and _S. tawilis_ have length type of total length.|
|Crabs|Carapace width for most crabs, and Carapace length for _Ranina_ and _Birgus_||
|Cephalopods|Maximum  length}||
|Lobsters|Body length||
|Shrimps|Body length||
|Stomatopods|Body length||



These are the questions that are asked for length measurements. These questions will be repeated.

|#|What you selected in Question # 2|Questions|Description|Constraint|
|---|---|---|---|---|
|10|Listing of lengths|Length|You will input the length of a measured individual|Numeric values greater than zero but should not exceed max length of the species|
|11|Length weight|Length|Lenght of a measured individual|Numeric values greater than zero but should not exceed max length of the species|
|12|Length weight|Weight|Weight of a measured individual|Numeric values greater than zero|
|13|Length frequency|Length class|Length class usually in intervals of half a cm|Numeric values greater than zero|
|14|Length frequency|Frequency|Number of individuals belonging to the length class|Numeric values greater than zero|

Note that for lengths, we are able to use a constraint that it should not exceed that max length of the species. This is possible because one of the CSV files that you uploaded into your device contains length data for most of the fish species that are used for food. That length data in turn was taken from FishBase.

For length-weight data, if the sum of weights for the species exceeds that weight declared in catch composition, a red warning note will be displayed.

Lastly, if you want to include gonadal maturity, sex, length, and weight for individuals belonging to the same species, these repeating set of questions will be asked.
|#|Question|Description|Constraint|
|---|---|---|---|
|15|Length of individual|Input the length of an individual from the species group|Numbers greater than zero but not to exceed max length of the species|
|16|Weight of individual|Input the weight of an individual|Numbers greater than zero|
|17|Sex|Select one item from the list|none|
|18|Maturity stage|Select one item from the list|none|
|19|Weight of stomach content|Input weight|Numbers greater than zero|