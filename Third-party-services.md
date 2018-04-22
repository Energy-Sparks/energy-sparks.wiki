Which third-party services does the application currently rely on, and how?

Note: some of the hosting is currently run by Bath:Hacked and @ldodds so will need to be migrated to accounts owned by EnergySparks.

## Production

* Google Analytics
* [Mailgun](https://www.mailgun.com/) for sending password reset reminders
* [Digital Ocean](https://www.digitalocean.com/) - the live server is a 1GB memory, 30gb disk Ubuntu 16.04 droplet
* [Amazon RDS](https://aws.amazon.com/) - `db.t2.medium` instance for database
* [Bath: Hacked data store](https://data.bathhacked.org) to retrieving the energy usage data published by the council
* names.co.uk - domain name registrar
* rimuhosting.com - currently running DNS 

## Staging

* Heroku - for the test server
* [Amazon RDS](https://aws.amazon.com/) - for database `db.t2.micro` instance

## Development

* Github - for the code
* Travis-CI - for automated builds