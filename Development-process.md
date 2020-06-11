The basic development process is:

* Create a new local branch from `master` in git for the bug fix or new feature
* Make the relevant code changes, adding rspec tests as required
* Push the code to the github repository and create a new pull request, assign to yourself
* Wait for [the travis build](https://travis-ci.org/BathHacked/energy-sparks) to complete to confirm tests run successfully
* Also check for feedback from [Code Climate](https://codeclimate.com/github/BathHacked/energy-sparks/) and make any suggested changes as required
* Deploy to the test environment and tag with 'On test'
* Ask for feedback/review by adding a reviewer
* Once the reviewer has approved and everything is ok on test, then..
* Merge the pull request

Releases to production and test are currently done manually. See [[Releasing the application]].

## Testing 

* Tests are implemented as rspec tests which can be found in the `spec` directory. 
* There's a mixture of approaches to setting up test data. We use [FactoryGirl](https://github.com/thoughtbot/factory_bot) in some places, static `fixtures` in others
* All system tests use ```rspec``` too, there are no Cucumber tests any more
* Coverage reports are generated into the `coverage` directory automatically after running the tests

## Staging/Test Server

* The staging server at [`test.energysparks.uk`](test.energysparks.uk) is another ElasticBeanstalk AWS instance
* It has a copy of production data, with some anonymisation
* It runs all of the usual data load jobs, content generation
