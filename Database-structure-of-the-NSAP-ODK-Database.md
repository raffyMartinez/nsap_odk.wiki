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


