#How does it fit together

## Web application

Energy Sparks is a relatively straightforward Ruby on Rails web application with a Postgres database. It uses customised Bootstrap for styling.

### Asset management

The application was initially developed using sprockets for asset manangement, but following the upgrade to Rails 6 and the addition of ActionText, the webpacker asset pipeline was also added. They work in harmony together but it would be good one day to migrate everything from sprockets to webpacker.

### CDN

A CDN is used on test and production to handle all static assets. This is provided by AWS CloudFront

### Caching

The production application uses a file store cache. Previously it did use in-memory cache, but the analytics code has a high memory requirement for an aggregated school and memory is more limited than file space on the server.

### User authentication and authorisation

The Devise and CanCanCan libraries are used for user authentication and authorisation

## Analytics Code base

The analytics code is hosted in a separate github [repository](https://github.com/PhilipTB/energy-sparks_analytics) and is used to provide the advanced analytics of the usage data, weather data etc. It is a required dependency of the web application.

Most of the charting is handled by the analytics too, along with the equivalences.

The repo is referenced in the Gemfile as a github repo, with versioning to enable versioned releases.

Currently the code is namespaced as 'dashboard' which is an historical anomaly as the analytics code was originally providing content for an analytics dashboard. A future refactoring should move it in to a more appropriate namespace.

## How does meter reading data enter the system?

All Energy Sparks data is imported from an AWS S3 bucket specific to the environment, i.e. development, test (or staging) and production. The import data rake task is triggered by a cron job. When the data is imported from the S3 bucket, it is stored within the ```amr_data_feed_readings``` table which aims to store the data in 'raw' format, i.e. no conversion is made of the data, including dates, it's all strings in whatever format the CSV provided it.

This data is not used explicitly by the system, but is first validated.

Energy Sparks currently supports three methods of data retrieval to get the data in to the S3 bucket:

### FTP

This is currently only used for the Bath & North East Somerset (B&NES) data. Every evening they produce a zipped CSV file with 30days worth of readings for a large amount of council properties, not just schools. There is also a 'full' dump of historic data on the FTP server, but this needs to be requested to be refreshed.

A simple [bash script](https://github.com/BathHacked/energy-sparks/blob/master/bin/fetch_banes_files_and_push_to_S3.sh) retrieves the 30 day CSV file and places it in the S3 bucket.

The FTP script is triggered by a cron job.

### Email

Most suppliers send a daily CSV file, attached to an email. The structure of the CSV files are *usually* consistent for a supplier, but may differ between them. These are all sent to a single gmail account which have filters set up. These filters forward the email on to a special email address specific to the supplier/file format.

The special email addresses are all handled by AWS SES (Simple Email Service) which has incoming rules for incoming emails. The SES rules trigger a set of AWS Lambda functions for which the code is also in the Energy Sparks repository in a [data pipeline directory](https://github.com/BathHacked/energy-sparks/tree/master/data-pipeline). The Lambda code is managed and deployed using the Serverless framework - more information about this is held in the [README](https://github.com/BathHacked/energy-sparks/blob/master/data-pipeline/README.md).

The Lambda functions extract any attachements, unzips them if required, remove any special characters which are in there and places the CSV file ready for import in the relevant S3 bucet.

The Lambda functions run automatically when an email arrives.

### API

The only API currently supported is the Low Carbon Hub API - this provides Solar PV data. The interface code for this is in the Analytics code base, but there is a [rake task](https://github.com/BathHacked/energy-sparks/blob/master/lib/tasks/amr_importer/import_low_carbon_hub_readings.rake) and service to handle it in the Energy Sparks code base.

## How does other data enter the system

Energy Sparks also uses daily temperatures, the carbon intensity figures and solar PV generation information to perform it's analyis in the analytics code base. The actual downloading code which interfaces with the various APIs is in the analytics code base, it does extra things like attempting to fill in gaps. That code though is wrapped in the energy sparks code base and is called via a rake task.

### Carbon Intensity data

A [rake](https://github.com/BathHacked/energy-sparks/blob/master/lib/tasks/data_feeds/carbon_intensity_loader.rake) task runs every day to retrieve this data using a cron job. 

### Daily Temperatures

Currently this is retrieved from the Dark Sky API - however, as Dark Sky have been bought by Apple, they have announced that the API will be discontinued in the future. Again a [rake](https://github.com/BathHacked/energy-sparks/blob/master/lib/tasks/data_feeds/dark_sky_temperature_loader.rake) task is used, run by a cron job.

### Solar PV 

This is retrieved from an API provided by The University of Sheffield. A [rake](https://github.com/BathHacked/energy-sparks/blob/master/lib/tasks/data_feeds/data_feeds_solar_pv_tuos_loader.rake) task is used, run by a cron job.





