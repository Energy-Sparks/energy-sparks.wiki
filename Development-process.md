The basic development process is:

* Create a new local branch from `master` in git for the bug fix or new feature
* Make the relevant code changes, adding rspec and/or cucumber tests as required
* Push the code to the github repository and create a new pull request
* Wait for [the travis build](https://travis-ci.org/BathHacked/energy-sparks) to complete to confirm tests run successfully
* Ask for feedback/review (as required)
* Merge the pull request

Merges into `master` will lead to Travis automatically deploying the latest code to the test server running at `test.energysparks.uk`.

Releases to production are currently done manually. See [[Releasing the application]].

## Testing 

* Tests are mostly implemented as rspec tests which can be found in the `spec` directory. 
* There's a mixture of approaches to setting up test data. We use [FactoryGirl](https://github.com/thoughtbot/factory_bot) in some places, static `fixtures` in others and VCR for testing integration with remote APIs (e.g. Socrata)
* There are a couple of Cucumber based tests of the front-end. There isn't nearly enough of these!
* Coverage reports are generated into the `coverage` directory automatically after running the tests

## Staging Server

* The staging server at [`test.energysparks.uk`](test.energysparks.uk) is a heroku application running in a Heroku account owned by Bath:Hacked. 
* It's automatically redeployed after new code is merged to master
* It only has a limited set of data (e.g. 3 schools, only historical data) in it, to help with doing some manual testing and sign-off of new features
* It has limited resources (its a free dyno, with a free database) so could be replaced
* No data loading happens on the test server
