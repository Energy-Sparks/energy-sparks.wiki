In addition to the web application, there are a number of background processes that automatically run at different times of the day.

This page lists each of the processes, with a brief overview of what they do.

For developers, the [latest configuration can be found here](https://github.com/Energy-Sparks/energy-sparks/blob/master/.ebextensions/cronjob.config).

|Time|Process|
|----|-------|
|2.00am|Refresh the application Google sitemap to list schools, etc created in last 24 hours|
|3.00am|Load the last 24 hours of data of [Carbon Intensity](https://github.com/Energy-Sparks/energy-sparks/wiki/Energy-Generation#carbon-intensity-data) data.
|3.30am|Load the last 10 days of [Solar PV data from Sheffield Uni](Sheffield-PV-Live-Data)|
|3.45am|Load the last 24 hours of [temperature data from Dark Sky](Dark-Sky-Temperature-Data)|
|3.50am|Load the last 24 hours of temperature data from Meteostat|
|4.00am|FTP data for B&NES and push to S3|
|4.00am|Import data fron N3RGY API|
|4.10am|Backfill [temperature data from Dark Sky](Dark-Sky-Areas) if there aren't enough readings for each area|
|4.15am|Backfill temperature data from Meteostat if there aren't enough readings for each area|
|4.30am|Backfill [Solar PV data from Sheffield Uni](Sheffield-PV-Live-Data) if there aren't enough readings for each area|
|4.45am|Import all AMR data from CSV files on S3|
|5.00am|Import [Low Carbon Hub](https://github.com/Energy-Sparks/energy-sparks/wiki/Energy-Generation#low-carbon-hub-pv-data) meter readings|
|5.05am|Import [Solar Edge](https://github.com/Energy-Sparks/energy-sparks/wiki/Energy-Generation#solar-edge) PV meter readings|
|5.10am|Import data from N3RGY API
|5.20am|Import tariff data from N3RGY API
|5.30am|Validate AMR readings for each school|
|5.45am|Run the content batch process for each school|
|6.45am|Weekly, on Monday. Upload aggregated schools data to S3|
|7.30am|Upload unvalidated schools to s3|
|7.45am|Generate email and SMS alerts for schools|
|8.45am|Send daily notification email for imports|
|3.00pm|Second run of the Sheffield Solar PV data import|

Data delivered via email is processed [as the emails are received](https://github.com/Energy-Sparks/energy-sparks/wiki/How-does-it-fit-together%3F#email)

