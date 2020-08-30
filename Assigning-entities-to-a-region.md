After creating fishery entities, then we can start assigning or copying these entities to an NSAP Region. As an example, we will populate Region 4 with the entities we need.

The procedures described in this page also applies to assigning a fishing ground to and FMA, as well as assigning  landing site to a fishing ground.

From the **Edit** menu, choose **NSAP Regions**

<img src="https://user-images.githubusercontent.com/32430299/91650592-15dc6680-eab4-11ea-9b40-6ca1134ff721.jpg" alt="NSAP Regions menu option from the Edit menu" width="250">
<br><br>

We select one region for editing. In our example, we selected Region 4A. To start editing, we click on the Edit button or we double click on the region's row. This will open a new window where we can edit the properties of a region.

From our example, we see the number of gears, fishing vessels, and enumerators assigned to a region. If you are working on a new database, these numbers will be zero.

<img src="https://user-images.githubusercontent.com/32430299/91650596-1a088400-eab4-11ea-8ea3-faba6d8d595a.jpg" alt="Edit window for regions" width="700">
<br><br>

You can view the entities that have been copied to a region. For example, to see what fishing gears are there for a region, just click on the property named Number of gears. A table will appear on the bottom of the form showing a list of gears. This example is from Region 4B.

<img src="https://user-images.githubusercontent.com/32430299/91650594-183ec080-eab4-11ea-9211-fececb551924.jpg" alt="Table showing gears assigned to a region" width="400">
<br><br>
To view the vessels and enumerators assigned to a region, just click on the respective row.
<br><br>

Notice that there is no row for Number of fishing grounds. The reason is that fishing grounds are not directly assigned to NSAP Regions; instead they are assigned to the FMA that is part of a region. So if we click on the row for Number of FMAs, we will see on the table at the bottom the names of fishing grounds that have been assigned to FMAs.

<img src="https://user-images.githubusercontent.com/32430299/91650687-3f49c200-eab5-11ea-903a-6ecd8f67ceb3.jpg" alt="FMAs assigned to a region shown in a table and showing fishing grounds belonging to an FAM" width="400">
<br><br>

If you want to assign another fishing gear to a region, just click on the Add button.
<img src="https://user-images.githubusercontent.com/32430299/91650791-91d7ae00-eab6-11ea-9beb-4166d6d39f5d.jpg" alt="Adding another fishing gear to a region" width="700">
<br><br>
Select from the drop-down list the fishing gear that you want to add.
<br>
<img src="https://user-images.githubusercontent.com/32430299/91650790-900dea80-eab6-11ea-97da-7dd28a918295.jpg" alt="Dropdown list of fishing gears" width="400">
<br><br>
Where is this list from? This list is derived from the database of fishery entities that we discussed in [Creating and editing fishery entities](https://github.com/raffyMartinez/nsap_odk/wiki/Creating-and-editing-fishery-entities). So whenever we assign an entity to a region, those entities are the ones we created earlier.

If a fishing ground name is not found in the list, then we have to go back one step and follow the procedure described in [Creating and editing fishery entities](https://github.com/raffyMartinez/nsap_odk/wiki/Creating-and-editing-fishery-entities)

There is a way to directly add a new entity while assigning it to an NSAP region, an FMA, or a fishing ground. Whenever a property label has an asterisk, it means that you can double click on that property to create a new fishery entity. For example, if we want to add a new fishing gear to a region, we double click on the label with an asterisk which is Gear* in our example. We can now add a new fishing gear entity and have it assigned to an NSAP region in one step.
<img src="https://user-images.githubusercontent.com/32430299/91651862-52b05980-eac4-11ea-8e6e-d5945ca9f5a4.jpg" alt="Add fishing gear direct" width="800">
<br><br>