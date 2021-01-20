This is currently only used for the Bath & North East Somerset (B&NES) data. Every evening they produce a zipped CSV file with 30days worth of readings for a large amount of council properties, not just schools. There is also a 'full' dump of historic data on the FTP server, but this needs to be requested to be refreshed.

The FTP script is triggered by a cron job. A simple [bash script](https://github.com/BathHacked/energy-sparks/blob/master/bin/fetch_banes_files_and_push_to_S3.sh) retrieves the 30 day CSV file.

We uncompress the file if necessary, and rename it with a timestamped name (like "30days-14-10-2020.csv", where the datestamp is the date for yesterday).

Then we move the renamed file to the S3 data feeds bucket (configured with the AWS_S3_AMR_DATA_FEEDS_BUCKET environment variable), in the "banes" subfolder, and remove the local copy.

Any file in the S3 bucket will be picked up and processed by the importer.