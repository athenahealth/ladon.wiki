# Ladon Beta Transition Guide

This page describes the primary differences between the Ladon Beta and it's subsequent 1.0 release. It also describes suggested ways to address updating existing Beta code to the 1.0 release.

## Ladon::Core::TestBase
This class no longer exists in Ladon 1.0. The roughly analogous replacement is the `Ladon::Automator::ModelAutomation` class, which is located in `lib/automator/model_automation.rb`.

### `starting_page`
In the Beta, you had to define this method and return a `PageObject`, so your test would know what state to start from. You still have to do this, but how you do so has changed: rather than define a "starting state", you build an instance of the model you want to use. Your `ModelAutomation` subclass must define (or inherit from a class that defines) a `build_model` method. This method *must* return a `Ladon::Modeler::FiniteStateMachine` instance (or instance of a subclass thereof) that your automation will use during execution. As part of creating your FSM model, you will need to specify your starting state by calling `use_state_type`.


## Ladon::Core::PageObjectBase
This class no longer exists in Ladon 1.0. `PageObjectBase` would be a subclass of `Ladon::Modeler::State`, located in `lib/modeler/state.rb`. You can see an example of creating a `PageObjectState` class in the `ladon-examples` repository.