A number of data feeds for [[Energy Usage]] are set to the application as email attachments. Few of the energy data providers offer an API and those that are available are very different.

Most, if not all, offer an option to receive meter readings via email as a CSV attachment. The formats can vary, but processing of email provides a consistent (if not ideal) way to receive data from schools.

This part of the system works as follows:

* Meter data for a specific school, or group of schools is sent to an email address which we provide to them, e.g. `school-prefix@something.energysparks-uk`
* Emails are received via Amazon Email Service which has been configured with rules to place emails into S3 buckets
* As emails are received they are automatically processed via Amazon lambda functions to take them through a simple [data pipe-line](https://github.com/Energy-Sparks/energy-sparks/tree/master/data-pipeline) that extracts the attached CSV files (which might be zipped) and place them into a bucket for processing
* Unprocessed data files are picked up and loaded into the system as part of the regular [[Background processes]].

The email rules are configured in the Amazon SES service. Copies of the data are made for the development, test and production buckets.

The code and configuration for the lambda functions is in the [data-pipeline](https://github.com/Energy-Sparks/energy-sparks/tree/master/data-pipeline) folder of the application.
 