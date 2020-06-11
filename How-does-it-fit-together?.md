#How does it fit together

## Web application

Energy Sparks is a relatively straightforward Ruby on Rails web application

### Asset management

The application was initially developed using sprockets for asset manangement, but following the upgrade to Rails 6 and the addition of ActionText, the webpacker asset pipeline was also added. They work in harmony together but it would be good one day to migrate everything from sprockets to webpacker.

### CDN

A CDN is used on test and production to handle all static assets. This is provided by AWS CloudFront

## User authentication and authorisation

The Devise and CanCanCan libraries are used for user authentication and authorisation

