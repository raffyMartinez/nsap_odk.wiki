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
            ** "SpeciesRefNo": 1419, **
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

2. 