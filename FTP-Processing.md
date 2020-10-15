Data for Bath & North East Somerset is delivered by FTP.

The file will be called either "30days.csv" (if uncompressed) or "30days.zip" (if compressed).

During the overnight run, we log in to the FTP server and retrieve the file.

We uncompress the file if necessary, and rename it with a timestamped name (like "30days-14-10-2020.csv", where the datestamp is the date for yesterday).

Then we move the renamed file to the S3 data feeds bucket (configured with the AWS_S3_AMR_DATA_FEEDS_BUCKET environment variable), in the "banes" subfolder, and remove the local copy.

Any file in the S3 bucket will be picked up and processed by the importer.