# Ladon Beta Transition Guide

If you used the Beta, moving to 1.0 should be fairly straightforward. Ladon 1.0 is primarily a rewrite of the Beta to clean up its design, and to add features and power that the Beta lacked. Conceptually, Ladon remains the same.

## What's Changed?

### Purpose

Ladon 1.0 is not tightly coupled with Web Application testing, as the Beta was. The ideas Ladon brings to web app testing are useful outside of that context, so the framework has been generalized to fulfill other needs too. 

**To use Ladon for web app testing:** use it in conjunction with [the ladon-watir project](https://gitlab.athenahealth.com/ladon/ladon-watir).

### Removed

The `harness.rb` runner is replaced by `ladon-run`; see [the "Running Ladon" docs](#running-ladon).

The following components have been moved to `ladon-watir`:
- `browser.rb` / `Ladon::Core::Browser`
- Dependencies on:
  - `selenium-webdriver`
  - `watir-webdriver`
  - `page-object`

### Renamed

| Beta Name | 1.0 Name | Notes |
| -------------- | --------------| -------- |
| `Ladon::Core::TestBase` | `Ladon::Automator::Automation` | See also: `Ladon::Automator::ModelAutomation` |
| `Ladon::Core::PageObjectBase` | `Ladon::Watir::PageObjectState` | See the `ladon-watir` project for `PageObjectState` |

## Beta aspects removed

- No more `@test_run`. Your `Automation`s and `ModelAutomation`s **are** your `@test_run` when they're running. That means `assert`, `log`, etc., are all methods to be called on your automation itself
  - `State`s (or Page Objects, as we called them in the Beta) do not have built-in access to a `@test_run` anymore. You **can** opt to give your States access to your Automation, but you should seriously consider whether or not you want your model to have power over your automation.
- No more `start_timer` or `finish_timer` methods; `@timer` now has a single `for(name)` method that takes a block and automatically records its start and end times

## 1.0 New Features & Additions

- Support for `Flags`: a solution for specifying arguments to Automations, requiring explicit defaults
- `Graph`s and `FiniteStateMachine`s as first-class citizens (as opposed to implicit graphs as used in the Beta)
  - `starting_page` no longer used; your `ModelAutomation`s must build a `FiniteStateMachine` to use as the `model`. When your automation builds its model, it should create it with a starting state, etc. The `ladon-watir` gem may provide the groundwork for this.
- The logging built into `Automation` and `ModelAutomation` now includes convenience methods for making log statements at the defined levels.
  - No more calling `@logger.log('your message here', level: :INFO)` -- now it's as easy as `@logger.debug('your message here')`
- As mentioned above, call `@timer.for('name for timing entry') { # whatever block activity to time }` to record how long something takes to execute
- Every `Automation` requires a `Ladon::Automator::Config` to be initialized; these configs should provide everything your automation needs to start up



