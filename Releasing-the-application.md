Currently the application is released to production as a manual process.

The releases are automated by [Capistrano](http://capistranorb.com/).

## Production deploy

For this to work your current user must be able to ssh into the production server. If you don't have access, then ask the project lead for help/permission.

The process of deploying is:

```
cap production deploy
```

See `config/deploy.rb` and `config/deploy/production.rb` for the configuration and steps.

**Note: the process of rolling back a release, is not well tested. We are relying on Capistrano default behaviour**

### Staging server deploys

The staging server is currently automatically deployed by travis. It's not using capistrano, just a simple set of steps configured in `.travis.yml`

This sets up the correct database environment, deploys the code and runs the migration scripts. The rest (e.g. web server restarts) is handled by Heroku.