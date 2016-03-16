# Sauce Ruby Integration

#### Process

- One repo per shippable software unit
- Pull request model using forks and a commit history of [logical changes](https://github.com/appium/appium/pull/920#issuecomment-21588553)
- On each pull request:
  - Tests must pass before merging
  - Code coverage must not regress
  - Style check must pass
- Readme with badges to easily see latest released version, build status, and coverage percentage

#### Technology

- [Travis CI](travis-ci.org) for continuous integration
- [RSpec](https://github.com/rspec/rspec) for tests
- [coveralls](coveralls.io) for code coverage
- [rubocop](https://github.com/bbatsov/rubocop) for static code analysis / style check

#### Scope

- New gem for file parallel execution based on [parallel_tests](https://github.com/grosser/parallel_tests)
- New gem for test parallel execution based on [parallel_split_test](https://github.com/grosser/parallel_split_test)
- New gem for Sauce integration (may be based on [sauce_whisk](https://github.com/saucelabs/sauce_whisk))
  - Pass metadata to Sauce such as pass/fail
  - Integrate properly with Sauce Jenkins plugin
  - Support modern Ruby and RSpec
  - Retry support (may be based on [rspec-rerun](https://github.com/dblock/rspec-rerun))

#### Finished

- New parallel execution gem [test-queue-split](https://rubygems.org/gems/test-queue-split) (based on test-queue)
- sauce_ruby gem replacement [sauce_rspec](https://github.com/bootstraponline/sauce_rspec)
- [rspec-retry](https://github.com/NoRedInk/rspec-retry) works as is for retrying failed tests

#### Timeline

Estimated timeline is 2-3 months. Gems will be transferred to the Sauce Labs organization after being used in a production test suite to ensure quality.

#### Future

After the initial scope is complete, it may make sense to migrate the following gems to Sauce as well. These gems already exist and are at 100% code coverage.

- [sauce_platforms](https://github.com/bootstraponline/sauce_platforms) - Easily specify Sauce Platforms and get an immediate exception upon an invalid request.
- [rspec_flake](https://github.com/bootstraponline/rspec_flake) - Measure flakiness of rspec tests on Sauce. Parses rspec_junit output to identify per file times (useful for improving parallel_tests performance)
- [rspec_junit](https://github.com/bootstraponline/rspec_junit) - JUnit XML reporting for use with the Sauce Labs Jenkins plugin. Includes timing information about individual tests. 