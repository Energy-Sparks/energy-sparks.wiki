The application has a few rake tasks that are provided to support importing data.

The application currently reads all data from [the Bath: Hacked data store](https://data.bathhacked.org/) using its API. 

## Importing bulk readings for all new meters

To load data for all meters that have just been added to the application, e.g. when [[Enrolling a school]], run the following command, substituting an appropriate date for `YYYY-MM-DD`. 

```
bundle exec rake loader:import_school_readings[YYYY-MM-DD]
```

This will load data for any meter associated with enrolled schools that **don't have any meters readings stored**. This is to avoid reloading data for existing schools and meters. 

This means that currently this task can't be used to back-fill data for a school that has existing meters with reading, other than by using the task described below.

## Importing bulk readings for a single meter

There's a rake task to allow importing data from a specific data, for a single meter. This can be used to individually back-fill data for meters that have some existing readings.

```
bundle exec rake loader:import_meter[METER_NO, YYYY-MM-DD]
```

Specify the correct meter number and date.

Adapting the existing code to `lib/loader/energy_importer.rb` to allow backfilling of data for a whole school should be relatively straight-forward (if potentially very slow).

## Reading meters

The daily task to import new meter readings is run automatically as a cron job. To run this manually (e.g. to force an import before the next daily run):

```
bundle exec rake loader:read_meters
```

## Potential issues

### ssh session timeouts

The loading of data for a new school or schools, particularly those with many different meters can take a long time (e.g. 4-5 hours). To avoid any potential issues with ssh session timeouts, it might be worth running tasks using `nohup`, e.g:

```
nohup bundle exec rake loader:import_school_readings[YYYY-MM-DD]
```

### Race conditions

So far, we've been doing enrolling and bulk loading mid-morning or afternoon to avoid problems with a long running import still being active when the next daily import runs (e.g. at 6AM).

This __shouldn't__ cause any problems apart from unnecessary updates to data, but hasn't been tested.