Some notes about setting up a developer environment

## Install basic dependencies

EnergySparks is a Ruby on Rails application. It's been developed against the Postgres database. The source code is managed using git

You'll need to install:

* git
* Postgres
* Ruby 2.3.1 -- note the application could use newer versions, this is just currently what is configured in `.ruby-version`

Then you'll need to install [bundler](http://bundler.io/)

```
gem install bundler
```

## Grab the source code

```
git clone git@github.com:BathHacked/energy-sparks.git
```

All of the code and configuration will be in the `energy-sparks` directory

## Install Gem files

```
bundle install
```

## Setup development and test databases

Using either an admin tool, like [PgAdmin](https://www.pgadmin.org/) or the [`createdb`](https://www.postgresql.org/docs/9.1/static/app-createdb.html) command you need to create two databases:

* `energy_sparks_development`
* `energy_sparks_test`

The first is used to hold your local development database. The second database is used when running the automated tests.

## Create environment variables

The `.env` file in the `energy-sparks` directory contains environment variables used to config the application. It is never added to source control.

```
#Credentials for data load
SOCRATA_STORE=data.bathhacked.org
SOCRATA_TOKEN=...
SOCRATA_ELECTRICITY_DATASET=fqa5-b8ri
SOCRATA_GAS_DATASET=rd4k-3gss
SOCRATA_LIMIT=50000

#Required for devise. This key is for the test server
SECRET_KEY_BASE="..."

#Staging database configuration. Not required for development, but useful
#if you need to do any remote admin, e.g. RAILS_ENV=staging rails c
STAGING_DB_NAME=energysparks
STAGING_DB_HOST=...
STAGING_DB_USER=...
STAGING_DB_PASSWORD="..."

#Staging database configuration. Not required for development, but useful
#if you need to do any remote admin, e.g. RAILS_ENV=production rails c
PRODUCTION_DB_NAME=energysparks
PRODUCTION_DB_HOST=...
PRODUCTION_DB_USER=...
PRODUCTION_DB_PASSWORD="..."

#Google analytics tracking code
GOOGLE_ANALYTICS_CODE="UA-XXXX-Y"

#Mailgun API key and domain
MG_API_KEY="..."
MG_DOMAIN="mg.energysparks.uk"
```

You can get a `SOCRATA_TOKEN` by:

* registering on `data.bathhacked.org`
* from your profile page, create a new application
* the portal will generate a token for you - note it is the ```App Token``` you require, not the secret one.
* add the token to your `.env` file

## Initialise databases

**You will need to edit the `config/database.yml` file to set your postgres username and password. [There's a bug to fix this](https://github.com/BathHacked/energy-sparks/issues/327)**

You need to create the database tables in both the development and test databases. You can do this by running:

```
rake db:setup db:seed
RAILS_ENV=test rake db:setup db:seed
```

## Run tests

At this point you should be able to successfully run the tests:

```
rake
```

If you encounter any errors, ensure that you have created the correct databases, that the database can be accessed using the configured username and password, and run the commands to setup both databases

## Create test user and launch application

Launch the rails console and create an admin user (Note: this step should probably be part of the database seeds)

```
rails c
2.3.1 :001 > User.create(email: "leigh@example.org", password: "example1", role: "admin")
2.3.1 :001 > exit
```

You can then run the application:

```
rails s
```

Your application should now be running on `http://localhost:3000/`. You should be able to browse around and login and logout using the admin user.

## Load basic configuration

While your development application is now setup, it can be helpful to have some real data in the database. The following steps take you through getting the initial list of activities and eligible schools for B&NES into your development database.

These were run on the live server at the point of release, but the configuration may now have diverged from the live system, where it can be edited directly.

### Load the activities

There's a rake task to load activity data  into the database. This populates the ActivityCategory and ActivityType models

```
rake loader:import_activities[etc/banes-default-activities.csv]
```

There is a progression system, where schools are recommended a suitable next activity after they've completed one. The following step loads the current progression recommendations:

```
rake loader:import_activity_progression[etc/banes_activity_progression.csv]
```

### Load calendars and schools

This step loads a default calendar for BANES up until 2018. We're not using this feature currently, but as schools are currently associated with a calendar on creation, its worth doing

```
rails c
Loader::Calendars.load!("etc/banes-default-calendar.csv")
```

This step imports the B&NES schools that are currently eligible to be in EnergySparks.

```
rake loader:import_schools[etc/banes-eligible-schools.csv]
```

Once loaded, when you start you application you should see:

* a list of eligible schools
* when signed in as an admin, you can manage the schools, calendars, activities, etc via the "Manage" menu

## Load some data for a school

I've found it helpful to have some actual live data in my development environment for prototyping and manual testing. To setup loading you need to:

* Login as an admin user
* If you have an MPAN for an  active electricity meter or an MPRN for an active gas meter then make a note of this as you will need it when you add the appropriate meter. If not, you can [download the full CSV](https://data.bathhacked.org/Government-and-Society/BANES-Energy-Data-Electricity/fqa5-b8ri) from the BathHacked datastore and find one related to the relevant school. The gas one is [here](https://data.bathhacked.org/Environment/BANES-Energy-Usage-Gas/rd4k-3gss)
* Find the school, and then choose "edit" from its homepage
* Add one or more meters using the relevant MPAN or MPRN as the 'meter number' (Note: there's [a bug here](https://github.com/BathHacked/energy-sparks/issues/319), you'll need to hit back to edit the school again)
* Once you've added the meters, change the school to "enrolled" by ticking the relevant checkbox 

Once that is done the school is properly configured and, assuming you have the relevant `SOCRATA_*` environment variables in your configuration file, you can run the following task from the command-line (amending the date as appropriate)

```
rake loader:import_school_readings[2018-04-01]
```

For more background see [[Enrolling a school]].

