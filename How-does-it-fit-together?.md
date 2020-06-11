#How does it fit together

## Web application

Energy Sparks is a relatively straightforward Ruby on Rails web application with a Postgres database. It uses customised Bootstrap for styling.

### Asset management

The application was initially developed using sprockets for asset manangement, but following the upgrade to Rails 6 and the addition of ActionText, the webpacker asset pipeline was also added. They work in harmony together but it would be good one day to migrate everything from sprockets to webpacker.

### CDN

A CDN is used on test and production to handle all static assets. This is provided by AWS CloudFront

### Caching

The production application uses a file store cache. Previously it did use in-memory cache, but the analytics code has a high memory requirement for an aggregated school and memory is more limited than file space on the server.

## User authentication and authorisation

The Devise and CanCanCan libraries are used for user authentication and authorisation

## Analytics 

The analytics code is hosted in a separate github [repository](https://github.com/PhilipTB/energy-sparks_analytics) and is used to provide the advanced analytics of the usage data, weather data etc.

Most of the charting is handled by the analytics too, along with the equivalences.

The repo is referenced in the Gemfile as a github repo, with versioning to enable versioned releases.