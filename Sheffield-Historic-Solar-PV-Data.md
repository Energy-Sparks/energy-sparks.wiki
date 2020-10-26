Data for historic solar PV values at geographic locations is downloaded nightly from Sheffield University (solar.sheffield.ac.uk).

The areas that we're interested in are setup in the admin interface as Solar PV Areas.

Overnight, the values for each Solar PV area are imported for the previous 10 days, and stored in the database.

If readings are missing (i.e. fewer than the expected number of day readings for each year) then a further job backfills the data. 

The backfilling is done for the last 4 years, and will insert new readings in the database, or update any existing readings for the given date.

The Solar PV areas have longitudes and latitudes associated with them, which are used to fetch the appropriate PV data. If the coordinates of the area are changed, the data is NOT automatically reset - there needs to be a manual process to either run the backfill process, or delete the old data (which will cause the backfill to run).