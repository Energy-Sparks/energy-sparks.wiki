Data for historical temperatures at geographic locations is downloaded nightly from the https://darksky.net/ service. This is used to process historical energy data.

Forecast temperature data is also downloaded when generating alerts, allowing us to indicate to users that they may want to adjust the heating. This is done on-demand.

For the historical data, the application is configured to fetch data from a number of "Dark Sky Areas". These are areas of the UK we are interested in and are configured via the admin interface. We then fetch the data from the nearest available source for each of those locations.

The readings are half-hourly, giving 48 readings per day.

If readings are missing (i.e. there are fewer than the expected number of day readings for each year) then a further job backfills the data. 

The backfilling is done for the last 4 years, and will insert new readings in the database, or update any existing readings for the given date.

The Dark Sky areas have longitudes and latitudes associated with them, which are used to fetch the appropriate PV data. If the coordinates of the area are changed, the data is NOT automatically reset - there needs to be a manual process to either run the backfill process, or delete the old data (which will cause the backfill to run).