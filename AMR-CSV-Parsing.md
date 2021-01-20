This page has some notes about how AMR CSV data is parsed and processed in the application.

# Overview

Most of the AMR data is provided as CSV files, the bulk of which is delivered via [[Email processing]] although some comes from [[FTP Processing]]. This all ends up in an AWS S3 bucket specific to the environment, i.e. development, test (or staging) and production. 

The import tasks is one of the [[Background processes]] and is triggered via a `cron` job.

The data picked up from S3 may be in a variety of CSV formats. These are reasonably consistent but have different column orders, headers, etc based on the feed.

The configuration information for each feed is stored in the database. The information is viewable by an Administrator in Energy Sparks, but requires developer intervention to amend or update.

During each run of the importer, a log record (`AmrDataFeedImportLog`) is generated for each CSV file, which indicates which configuration was used. The record captures any error messages and the number of records inserted or updated. 

The records from the CSV are parsed according to the configuration and, where necessary, the structure is adjusted to match our internal storage.

It is then stored within the ```amr_data_feed_readings``` table which aims to store the data in normalised format. E.g. as a series of 48 hour readings and with meter ids added where we can match MPAN/MPRNs from the data to those we have configured in the system. But no conversion is applied to the individual data points or data: it's all strings in whatever format the CSV provided it.

This data is not used explicitly by the system. It first goes through [[AMR Data Validation]]. The output of that step is what is used in the application.

Errors and warnings from the loading process can be viewed by administrators.

# CSV Parsing & Feed Configuration

# CSV Validation

# AMR Data Management

