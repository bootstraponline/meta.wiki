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

#### Timeline

Estimated timeline is 2-3 months. Gems will be transferred to the Sauce Labs organization after being used in a production test suite to ensure quality.