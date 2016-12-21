# Ladon Beta --> 1.0 Change Guide

Some things have changed. We learned a lot from the Beta, and rewrote Ladon (hence "1.0") to add features and address issues. Conceptually, the Ladon framework is the same; however, the manner of implementation has changed.

Read on for more details.

[Or, skip straight to the athenaNet migration guide](https://gitlab.athenahealth.com/ladon/athenanet-automations/wikis/beta-transition-guide)

## What's Changed?

### Purpose

Ladon is no longer necessarily a "testing" framework -- it is an automation framework. Ladon 1.0 is not tightly coupled with Web Application testing, as the Beta was. The ideas Ladon brings to web app testing are useful outside of that context, so the framework has been generalized to fulfill other needs too. 

**To use Ladon for web app testing:** use it in conjunction with [the ladon-watir project](https://gitlab.athenahealth.com/ladon/ladon-watir).

### Terminology

Since automated testing is merely one type of automation, we don't call things "tests"; accordingly, `Ladon::Core::TestBase` is replaced by `Ladon::Automator::Automation` and `Ladon::Automator::ModelAutomation`.

### Removed

- The `harness.rb` runner is replaced; see [the "Running Ladon" docs](#running-ladon).
- `can_transition` and `transition_to`; transitions are now first-class citizens, represented as instances. See [the "Writing Ladon" docs](#writing-ladon).

### Relocated

The following components have been moved to [the ladon-watir project](https://gitlab.athenahealth.com/ladon/ladon-watir):
- `Ladon::Core::Browser`
- `Ladon::Core::PageObjectBase` (renamed to `Ladon::Watir::PageObjectState`)
- Dependencies on:
  - `selenium-webdriver`
  - `watir-webdriver`
  - `page-object`

### Nuances

- No more `@test_run`. Your `Automation`s and `ModelAutomation`s **are** your `@test_run` when they're running. That means `assert`, `log`, etc., are all methods to be called on your automation itself
- No more `start_timer` or `finish_timer` methods; `@timer` now has a single `for(name)` method that takes a block and automatically records its start and end times
- `State`s (or Page Objects, as we called them in the Beta) do not have built-in access to a `@test_run` anymore. You **can** opt to give your States access to your Automation, but you should seriously consider whether or not you want your model to have power over your automation.

## New Features & Additions

- Support for `Flags`: a solution for specifying arguments to Automations, requiring explicit defaults
- `Graph`s and `FiniteStateMachine`s as first-class citizens (as opposed to implicit graphs as used in the Beta)
  - `starting_page` no longer used; your `ModelAutomation`s must build a `FiniteStateMachine` to use as the `model`. When your automation builds its model, it should create it with a starting state, etc. The `ladon-watir` gem may provide the groundwork for this.
- The logging built into `Automation` and `ModelAutomation` now includes convenience methods for making log statements at the defined levels.
  - No more calling `@logger.log('your message here', level: :INFO)` -- now it's as easy as `@logger.debug('your message here')`
- As mentioned above, call `@timer.for('name for timing entry') { # whatever block activity to time }` to record how long something takes to execute
- Every `Automation` requires a `Ladon::Automator::Config` to be initialized; these configs should provide everything your automation needs to start up



