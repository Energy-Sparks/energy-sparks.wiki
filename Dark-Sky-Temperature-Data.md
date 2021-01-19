Data for temperatures at geographic locations is downloaded nightly from the https://darksky.net/ service.

The areas that we're interested in are setup in the admin interface as Dark Sky Areas.

Overnight, the temperatures for each DarkSky area are imported for the previous day, and stored in the database.

If temperature readings are missing (i.e. fewer than the expected number of day readings for each year) then a further job backfills the data. 

The backfilling is done for the last 4 years, and will insert new readings in the database, or update any existing readings for the given date.

The Dark Sky areas have longitudes and latitudes associated with them, which are used to fetch the appropriate temperature data. If the coordinates of the area are changed, the data is NOT automatically reset - there needs to be a manual process to either run the backfill process, or delete the old data (which will cause the backfill to run).