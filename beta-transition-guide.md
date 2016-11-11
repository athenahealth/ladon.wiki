# Ladon Changelist / Transition Guide

This page describes the primary differences between the Ladon Beta and it's subsequent 1.0 release. It also describes suggested ways to address updating existing Beta code to the 1.0 release.

## Running Ladon scripts

**Beta:** `harness.rb [FLAGS]`

**1.0:** `ladon-run [FLAGS]`


*Note:* `ladon-run` does not support running multiple scripts as a single command. It is a tool for running a single Ladon automation script with a single configuration. It turns out that running a bunch of Ladon scripts is merely a sub-type of `Automation`. A utility for this type of automation (let's call it "orchestration") may be added in the future.

## Beta aspects removed

- `watir-webdriver`, `selenium`, `page-object`, and friends are no longer baked into the framework (as Ladon is no longer "just" a web testing tool)
- No more built-in `PageObjectBase` (see the `ladon-watir` repo for a de-facto standard implementation of Page Object States)
- No more built-in `Browser` (see the `ladon-watir` repo)
- No more `engine.rb` or `harness.rb` (see above, "Running Ladon scripts")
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

## Renames / Replacements

- `Ladon::Core::TestBase` replaced with `Ladon::Automator::ModelAutomation`; these are roughly equivalent, but `Automation` and `ModelAutomation` provide a lot more flexibility than `TestBase` ever had.



