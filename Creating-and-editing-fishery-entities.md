To begin creating and editing fishery entities,  look for the appropriate item in  **Edit** menu of the application.

<img src="https://user-images.githubusercontent.com/32430299/91635518-be92b380-ea2b-11ea-9f6c-66a96833883b.jpg" alt="Edit menu of the application" width="200">
<br><br>

As an example, to create fishing ground entities, we click on the Add button.

<img src="https://user-images.githubusercontent.com/32430299/91635612-7758f280-ea2c-11ea-9558-9e4331af1d24.jpg" alt="Creating a fishing ground entity" width="800">
<br><br>
We provide a 5-letter long identifier, and a name of a fishing ground. When saving, NSAP-ODK Database will ensure that all fields are provided for, the ID code for the fishing ground is unique and does not exceed required length, and lastly, the name is also unique.

To edit a fishing ground, we select one from the list of fishing grounds and then click on the Edit button.

<img src="https://user-images.githubusercontent.com/32430299/91635705-31505e80-ea2d-11ea-9714-daf8c8f2b5ca.jpg" alt="Editing a fishing ground" width="800">
<br><br>
We select an item in the list (Bohol Sea in our example). We can only change the spelling of the fishing ground name but not its code. When saving, NSAP-ODK Application will check that the changed name is not a duplicate of existing fishing ground names.

The same pattern applies for the rest of the entities that you see listed in the **Edit** menu except for fishing vessels and species names of both fish and invertebrates.

#### Fish species
The list of fish species is derived from a [page published by Fishbase](https://www.fishbase.se/FieldGuide/CountryFieldGuideList.php?requesttimeout=9999&Country=608). Adding a fish species to this list requires that you must provide all of the following.
1. Species name (genus and species)
2. Fishbase species ID
3. Family

It is strongly recommend to provide the max length as well as the length type to be used in length measurement of the species.

<img src="https://user-images.githubusercontent.com/32430299/91635950-3f06e380-ea2f-11ea-86c8-3afcaa7537a2.jpg" alt="Adding a fish species" width="500">

### Invertebrate species
The list of invertebrate fishery species were taken mostly from the FAO publications The Living Marine Resources of the Western Central Pacific [Volume 1: Seaweeds, corals, bivalves and gastropods](http://www.fao.org/3/w7191e/w7191e00.htm) and [Volume 2: Cephalopods, crustaceans, holothurians and sharks](http://www.fao.org/3/w7192e/w7192e00.htm)

The form for adding/editing an invertebrate species looks like the next example

<img src="https://user-images.githubusercontent.com/32430299/91636111-a8d3bd00-ea30-11ea-8cae-244e0b0f0c3a.jpg" alt="Adding an invertebrate species" width="500">
<br><br>

To prevent clashing of species IDs between fish and invertebrate species, all IDs for inverts start at a much bigger number - 500000.
When adding a new invert species, the generic and specific names must be given. The taxa of the new record must be provided as well. If possible, also include a length value as well as length type.

### Fishing vessels
The form for creating fishing vessels provide fields for entering the vessel name, the name of the owner, ID number, and dimensions of the vessel. Only the Sector field is required. However, you must provide either the name of the vessel or the owner's name. Ideally, the source of records for fishing vessels should be from the Vessel Registration Database from BFAR and should not be edited manually.

This is the form for adding or editing a fishing vessel

<img src="https://user-images.githubusercontent.com/32430299/91636338-4bd90680-ea32-11ea-8cbb-6f959344f2ba.jpg" alt="Adding a fishing vessel" width="500">
