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
SOCRATA_ELECTRICITY_DATASET=...
SOCRATA_GAS_DATASET=...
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

## Initialise databases

**You will need to edit the `config/database.yml` file to set your postgres username and password**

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

Launch the rails console and create an admin user (this should probably be in the database seeds)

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

```
rake loader:import_activities[etc/banes-default-activities.csv]
```

```
rake loader:import_activity_progression[etc/banes_activity_progression.csv]
```

```
rails c
Loader::Calendars.load!(".../etc/banes-default-calendar.csv")
```

```
rake loader:import_schools[etc/banes-eligible-schools.csv]
```

## Load some data for a school

Login as admin
Edit a school
Add one or more meters (noting there's a bug)

```
rake loader:import_school_readings[2018-04-01]
```
