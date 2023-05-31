# Using CSV with Excel

If you are trying to read a normal CSV file on a German Windows OS it will not be loaded correctly.
This is because Excel and the DataGatherer uses ";" as separator to prevent interferences with commas from the `ToString()`-Methods.

How to load the CSV (in Excel after 2016):

1. Create a new empty Excel-File.
2. Select a cell where the data should be inserted.
3. Go to Data > Get Data > From File > From Text/CSV (German: Daten > Daten abrufen > Aus Datei > Aus Text/CSV) and select the file.
4. Click Load & Your're Done.
