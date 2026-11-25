How to set up a developer environment

## Install basic dependencies

EnergySparks is a Ruby on Rails application. It's been developed against the Postgres database. The source code is managed using git and hosted on github. 

### Requirements

You will need an account with:

* github

You will ultimately need access to the AWS account

You'll need to install:

* git
* Postgres. The current live application is running Postgres 18
* Ruby 3.4.13 (check the `Gemfile` to be sure you are using the latest version)
* nodejs

There are some additional dependencies required for testing:

* imagemagick (`sudo apt install -y imagemagick`), required for image manipulation in ActiveStorage
* Chrome web driver (`sudo apt-get install chromium-chromedriver`), required for running Rspec tests using Selenium

For releasing code and managing our environment we use the [Elastic Beanstalk command-line](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/eb-cli3.html) tool and (more rarely) the [AWS command-line tool](https://aws.amazon.com/cli/). You'll need AWS access keys and secrets to configure access.

We would recommend:

* Using a ruby version manager, like [rvm](https://rvm.io), [rbenv](https://github.com/rbenv/rbenv) or [chruby](https://github.com/postmodern/chruby) to manage Ruby versions.

* Using a node version manager, like [nvm](https://github.com/nvm-sh/nvm) (see also [here](https://github.com/nvm-sh/nvm#bash) for `bash` and `zsh` scripts to automatically call `nvm use` using a `.nvmrc` file in the project directory) to manage versions of node

For [deploying to test and production](https://github.com/Energy-Sparks/energy-sparks/wiki/Hosting-and-deployment) you will also need some AWS command-line tools.

Note, on OSX, if installing Ruby fails with a message about openssl, you may need to specify a version, e.g.

```
ruby-install ruby-2.7.6 -- --with-openssl-dir="$(brew --prefix openssl@1.1)"
```

## Grab the source code

Clone the code from this repo

```
git clone git@github.com:Energy-Sparks/energy-sparks.git
```

All of the code and configuration will now be in the `energy-sparks` directory

## Install Gem files

From the `energy-sparks` directory:

```
bundle install
```

## Setup development and test databases

A fresh install of Postgres may need a user set up with permissions and a password. 

Example for user 'postgres', password 'postgres':

```
createuser postgres    # answer 'n' to questions
psql
alter user postgres with createdb login;
alter user postgres unencrypted password 'postgres';
```

If your postgres database has a username/password restriction, then you will need to add a few environment variables for Rails to use to connect to the development and test databases. See `database.yml`

A default macOS installation using the Postgres.app does not require these setting, but will likely be required on Ubuntu.

You may also need to update Postgres to allow local logins via username/password. Requires updating `pg_hba.conf`

Set these in a file called ```.env``` in the root directory of the checked out application.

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

You will be able to access some of the website running this locally, but without any further data, exploration and development will be limited. See later steps.

## Run tests

At this point you should be able to successfully run the tests:

Note: you might want to run a limited number of tests as the full suite takes a long time to run.

```
rspec
```

If you encounter any errors, ensure that you have created the correct databases, that the database can be accessed using the configured username and password, and run the commands to setup both databases

## Importing sanitised copy of database.

We typically use a sanitised copy of our test database in development. It provides a range of real-world data that can be useful for both development and testing. There is always a database dump available to the internal team.

If you have an export and are using the default postgres user to manage the databases then you can do:

```
rake db:drop db:create
psql -U <db-user> energy_sparks_development <  export.sql
rake db:migrate after_party:run
```

## Notes on exporting from another database

You can download a copy of the database using pg_dump, e.g.

```
pg_dump -h XXX.YYY.ZZZ.amazonaws.com -U <db user name> <db name> > output.sql
```

You'll need to rename the Postgres users in the `output.sql` using this `sed`. The below assumes you're using the default `postgres` user.

```
sed -i -e 's/energysparksproductiondbuser/postgres/' output.sql
```

## Run the application

Run `bin/dev` which starts the application server and webpack so that assets are hotloaded.

Otherwise `rails s` will work as normal. 

Or `SCOUT_DEV_TRACE=true rails s` to run the with Scout APM gem enabled for identifying performance issues on individual pages.

Your application should now be running on `http://localhost:3000/`. 

## Environment Variables	

For more advanced development, you may require some [[environment variables]]

## Local emails

Development mode uses mail catcher for sending mails - you need to install the [mailcatcher gem](https://github.com/sj26/mailcatcher) for this to work correctly. 

If you're on macOS (Monterey or greater) there may also be an extra step required for installation - see [this issue](https://github.com/sj26/mailcatcher/issues/430) for details. 

## Overcommit

Before committing any changes, make sure that ```overcommit``` is installed using ```overcommit --install```

## Serverless Data Pipeline

One part of the application relies on using Amazon lambda functions. If you're going to be working on the email processing, you also need to install the `serverless` framework and additional gems. More notes in [the background docs](https://github.com/Energy-Sparks/energy-sparks/tree/master/data-pipeline).

