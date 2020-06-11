How to set up a developer environment

## Install basic dependencies

EnergySparks is a Ruby on Rails application. It's been developed against the Postgres database. The source code is managed using git and hosted on github. 

### Requirements

You will need an account with:

* github

You will ultimately need access to the AWS account

You'll need to install:

* git
* Postgres
* Ruby 2.6.5 or later

We would recommend:

* Using a ruby version manager, like [rvm](https://rvm.io), [rbenv](https://github.com/rbenv/rbenv) or [chruby](https://github.com/postmodern/chruby)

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

Simplest option is to get Rails to build you an empty database. If your postgres database has a username/password restriction, then you will need to add a few environment variables for Rails to use to connect to the database. A default macOS installation using the Postgres.app does not require these setting. Set these in a file called ```.env``` in the root directory of the checked out application.

```
DEV_DB_HOST=localhost
DEV_DB_NAME=energy_sparks_development
DEV_DB_USERNAME=
DEV_DB_PASSWORD=
```
To create and run the migrations:

```
rake db:create db:migrate
```

You will be able to access some of the website running this locally, but without any further data, exploration and development will be limited.

For serious development, we would recommend downloading a copy of the Production database, anonymising the content by nobbling the Users. Assuming that you have a production user account, let's say with an email address of hi@example.com, then once you have imported the database, run the following

```
rails c
Contact.where.not(email_address: "hi@example.com").update_all(email_address: '', mobile_phone_number: '')
```

You can download a copy of the Production database *if* your IP address is added to the relevant RDS security group & you use the correct username and password for the database.

```
pg_dump -h XXX.YYY.ZZZ.amazonaws.com -U <db user name> <db name> > output.sql
```

## Create environment variables

The `.env` file in the `energy-sparks` directory contains environment variables used to config the application. It is never added to source control. To run the basic application, no variables are required. For some functionality though, you will want to set the relevant variables


### AWS environment variables

To access the AWS S3 buckets, either for downloading data or for using ActiveStorage, the following variables need to be set

```
### Required for importing data
AWS_S3_AMR_DATA_FEEDS_BUCKET

### AWS SDK picks these up for authentication
### As does storage.yml
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
AWS_DEFAULT_REGION

### Default bucket
### Referenced in storage.yml
AWS_S3_ACTIVE_STORAGE_BUCKET
```

### B&NES FTP variables

The application gets the Bath & North East Somerset data via SFTP and uses the following variables

```
BANES_SFTP_USER
BANES_SFTP_SERVER
BANES_SFTP_PASSWORD
```


### Twilo variables

The application can post SMS messages, if you were working on this part of the application, then you would need to set

```
### Essential to do the twilio SMS sending
TWILIO_ACCOUNT_SID
TWILIO_AUTH_TOKEN
#TWILIO_PHONE_NUMBER
```

### Analytics variables

The analytics code does some variable lookups, namely for authentication

Any Low Carbon hub data imports require these being set too

```

### Essential to do anything with analytics
ENERGYSPARKSDARKSKYHISTORICAPIKEY
ENERGYSPARKSDARKSKYFORECASTAPIKEY
ENERGYSPARKSMETOFFICEDATAPOINTAPIKEY

### Low carbon hub - on analytics - required to get data
ENERGYSPARKSRBEEPASSWORD
ENERGYSPARKSRBEEUSERNAME

### Debug for analytics
AWESOMEPRINT=on
```

### Mailchimp 

The application uses a Mailchimp form for registering users. You will need to set this if you want to do any local development on that form.

```
### Required for Mailchimp form only
MAILCHIMP_ENDPOINT
```


## Run tests

At this point you should be able to successfully run the tests:

```
rspec
```

If you encounter any errors, ensure that you have created the correct databases, that the database can be accessed using the configured username and password, and run the commands to setup both databases

## Run the application

The simplest way, without hotloading of assets is to run the application using the ```rails server``` or ```rails s``` command. However, the best way for development is to use the ```./run_server.sh``` script which will fire up the rails server and the wepback dev server so that the webpack based assets can be hot loaded.

Your application should now be running on `http://localhost:3000/`. 
