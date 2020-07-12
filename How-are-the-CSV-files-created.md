CSV files are created using a helper database application. 

These are some of the uses of the application.
1. The list of 3600+ species of fish from the Philippines that was [downloaded from Fishbase](https://www.fishbase.se/FieldGuide/CountryFieldGuideList.php?requesttimeout=9999&Country=608) is just a simple list and does not contain data on species ID, max length, family, length type, importance to the fishery, and catching methods. Using REST API, the data was queried from [fishbase.ropensci.org](fishbase.ropensci.org). 

To get the data, a 2-step query is made. The first is to get the fishbase species ID of a scientific name. For example, this query is used to get the species ID and other data for Siganus javus.

[`https://fishbase.ropensci.org/taxa?Genus=Siganus&Species=javus`](https://fishbase.ropensci.org/taxa?Genus=Siganus&Species=javus)

The response will be:

`{
    "count": 1,
    "returned": 1,
    "data": [
        {
            "SpecCode": 4618,
            "Genus": "Siganus",
            "Species": "javus",
            "SpeciesRefNo": 1419, 
            "Author": "(Linnaeus, 1766)",
            "FBname": "Streaked spinefoot",
            "FamCode": 413,
            "GenCode": 3273,
            "SubGenCode": null,
            "Remark": null,
            "SubFamily": null,
            "Family": "Siganidae",
            "Order": "Perciformes",
            "Class": "Actinopterygii"
        }
    ],
    "error": null
}`

Now that we have the species ID, we do the next query to get max length, length type and other useful information:


[`https://fishbase.ropensci.org/species/4618?`](https://fishbase.ropensci.org/species/4618?)

The response is:

`{
    "count": 1,
    "returned": 1,
    "data": [
        {<br>
            "SpecCode": 4618,<br>
            "Genus": "Siganus",<br>
            "Species": "javus",
            "Author": "(Linnaeus, 1766)",
            "SpeciesRefNo": 1419,
            "FBname": "Streaked spinefoot",
            "FamCode": 413,
            "Subfamily": null,
            "GenCode": 3273,
            "TaxIssue": 0,
            "Remark": null,
            "PicPreferredName": "Sijav_u7.jpg",
            "PicPreferredNameM": null,
            "PicPreferredNameF": null,
            "PicPreferredNameJ": null,
            "Source": "R",
            "AuthorRef": null,
            "SubGenCode": null,
            "Fresh": 0,
            "Brack": -1,
            "Saltwater": -1,
            "BodyShapeI": "short and / or deep",
            "DemersPelag": "reef-associated",
            "AnaCat": "oceanodromous",
            "MigratRef": 51243,
            "DepthRangeShallow": 0,
            "DepthRangeDeep": 20,
            "DepthRangeRef": 90102,
            "DepthRangeComShallow": 2,
            "DepthRangeComDeep": 20,
            "DepthComRef": 27115,
            "LongevityWild": null,
            "LongevityWildRef": null,
            "LongevityCaptive": null,
            "LongevityCapRef": null,
            "Vulnerability": 28.74,
            "Length": 53,
            "LTypeMaxM": "TL",
            "LengthFemale": null,
            "LTypeMaxF": null,
            "MaxLengthRef": 9710,
            "CommonLength": 30,
            "LTypeComM": "TL",
            "CommonLengthF": null,
            "LTypeComF": null,
            "CommonLengthRef": 9813,
            "Weight": null,
            "WeightFemale": null,
            "MaxWeightRef": null,
            "Pic": "SIJAV_U2",
            "PictureFemale": null,
            "LarvaPic": null,
            "EggPic": null,
            "ImportanceRef": null,
            "Importance": "commercial",
            "Remarks7": "See remarks.",
            "PriceCateg": "high",
            "PriceReliability": "Questionable: based on ex-vessel price for species in this genus",
            "LandingStatistics": null,
            "Landings": null,
            "MainCatchingMethod": null,
            "II": null,
            "MSeines": -1,
            "MGillnets": -1,
            "MCastnets": 0,
            "MTraps": -1,
            "MSpears": 0,
            "MTrawls": 0,
            "MDredges": 0,
            "MLiftnets": 0,
            "MHooksLines": 0,
            "MOther": 0,
            "UsedforAquaculture": "never/rarely",
            "LifeCycle": null,
            "AquacultureRef": null,
            "UsedasBait": "never/rarely",
            "BaitRef": null,
            "Aquarium": "commercial",
            "AquariumFishII": null,
            "AquariumRef": 27115,
            "GameFish": 0,
            "GameRef": null,
            "Dangerous": "venomous",
            "DangerousRef": 4537,
            "Electrogenic": "no special ability",
            "ElectroRef": null,
            "Complete": null,
            "GoogleImage": -1,
            "Emblematic": false,
            "Entered": 14,
            "DateEntered": "1991-08-23T00:00:00.000Z",
            "Modified": 949,
            "DateModified": "2016-06-24T00:00:00.000Z",
            "Expert": 48,
            "DateChecked": "1995-10-18T00:00:00.000Z",
            "Comments": "Occurs in small schools of up to 10 individuals or so, in shallow coastal waters, brackish lagoons and rocky or coral reefs.  Feeds on algae attached to the substrate and on floating algal fragments.  Found resting in midwater at depths of 2 to 6 m when not feeding.  Marketed fresh (Ref. 9813, 48637). Maximum depth from Ref. 027115.",
            "Profile": null,
            "TS": null,
            "Amphibious": null,
            "AmphibiousRef": null,
            "PD50": 0.5,
            "image": "https://www.fishbase.de/images/species/Sijav_u7.jpg"
        }
    ],
    "error": null
}`

The database is able to query all 3600+ items unattended and with good internet speed, takes less than a second to get the data for each species.

2. We