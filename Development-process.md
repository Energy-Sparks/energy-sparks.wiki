The basic development process is:

* Create a new local branch from `master` in git for the bug fix or new feature. (Note: We usually name the branch after the slug of the related Trello card, to allow some backtracking to original tickets)
* Make the relevant code changes, adding rspec tests, e.g. to demonstrate bug has been fixed or to fully test the new behaviour/code
* Handle any code quality feedback from rubocop or erb_lint. These will be produced automatically during the commit process (using overcommit)
* Push the branch to the main github repository and then create a new Draft pull request. For larger PRs, we often add checklists in the PR description to help clarify what has been done and what work is remaining.
* Wait for the Github Actions that run the rspec tests to complete, fixing any issues that come up
* Continue to iterate on the code as required, until ready for review. Update checklists as required.
* Before requesting a review, ensure there is a clear description of the changes in the pull request, including screenshots to highlight any UX/UI changes if necessary
* Request a code review from another developer. We may do two rounds of review for larger changes (a code review and an acceptance review of the new/revised behaviour)
* Once code is approved merge down into master
* After merging, deploy to the test environment so any further acceptance testing can happen with wider team. 
* Be sure to update Trello to move tickets from Doing, Done to Awaiting Review on Test, as code is merged and released to test
* Handle any further changes in a new PR

Releases to production and test are currently done manually. See [[Hosting and deployment]].

## Testing 

* Tests are implemented as rspec tests which can be found in the `spec` directory. 
* There's a mixture of approaches to setting up test data. We mostly prefer use of [FactoryBot](https://github.com/thoughtbot/factory_bot), static `fixtures` in others
* All system tests use ```rspec``` too
* Coverage reports will be generated into the `coverage` directory automatically after running the full test suite (although we rarely look at these)

## Staging/Test Server

* The staging server at `test.energysparks.uk` allows for acceptance testing. 
* It has a copy of production data, with some anonymisation
* It runs all of the usual data load jobs, content generation

## Migrations

The application uses standard Rails database migrations for database changes (don't use them for data migrations)

## After Party

The application uses [After Party](https://github.com/theSteveMitchell/after_party) for any data changes required (rather than having them in a database migration)