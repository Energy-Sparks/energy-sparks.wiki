The application only loads data for schools that have enrolled in the EnergySparks project.

The live application lists a number of eligible schools. These are schools that are part of the B&NES energy purchase scheme. This means the council has their energy usage data and can release it under an open licence with their permission.

The website documents [how a school can become enrolled](http://www.energysparks.uk/enrol).

Once a school has enrolled and its data is now on the Bath: Hacked data store there are some admin steps to be completed:

## Configure the gas and electricity meters

An administrator needs to edit the school on the live site to add all of the gas and electricity meters. (Note: there's [a bug here](https://github.com/BathHacked/energy-sparks/issues/319))

Once the meters have been added, the school needs also be marked as "enrolled".

The application only imports data for:

* schools that are enrolled
* meters that are configured in the application
* meters that are marked as enabled

## Load the archive data

To load archive data, ssh into the live server and run the following command, substituting an appropriate date for YYYY-MM-DD. This will load data for any meter associated with an enrolled schools that does not currently have any reading stored (this is just for safety to avoid reloading any existing data, but could be changed) 

```
bundle exec rake loader:import_school_readings[YYYY-MM-DD]
```

Typically the last 6-12 months of data are imported, but it could all be added. However this is a slow, long-running process. Ideally it should have completed before the next daily run of the import.

To avoid any potential issues with ssh session timeouts, it might be worth running the task using `nohup`, e.g:

```
nohup bundle exec rake loader:import_school_readings[YYYY-MM-DD]
```

Once the import has completed any **new** data for the school will load automatically when the next import is done. This is currently 6am (see `config/schedule.rb`).