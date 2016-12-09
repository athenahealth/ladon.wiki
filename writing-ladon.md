# Writing Ladon

This is a brief overview you can use to get started writing Ladon code.

*Note:* the Ladon framework is fully documented in `YARD` style; please read the docs!

## Models

You should always start with a solid idea of what you're modeling, why you're modeling it, and what components your model will need to accurately capture its subject. In short, you must iron out five key details:
* What system are you trying to model?
* What is a **state** in the model you will create?
* How will you define **transitions** between those states?
* How will you use the models you create?
* Where and how will you store your models and automations?

Once you have answered these questions, you can move forward with writing your Ladon model.

### Enumerate the states you want to model of your software system

**Best practice:** start with the state(s) that you'd call **starting states**

For example, if you're modeling a web application, your states may look something like:
* LoginPage _(starting state)_
* DashboardPage
* (etc...)

### Create `Ladon::Modeler::State` subclasses to represent each state

Once you have a list of your states, pick one to start working on; the "starting state" of your software is probably a good one to tackle first. 
*Best practice:* do many or all of your states share behavior? Subclass `Ladon::Modeler::State` and define a state type that your states can inherit from!

Example:

```ruby
# Our model's states are web pages, as the web app consists of various pages you can be using
class WebPageState < Ladon::Modeler::State
  # some common code here
end

# Models a hypothetical login page
class LoginPage < WebPageState
  # implementation code here, modeling the architecture of this state
  # in a web app example such as this, you might follow the "page object" design pattern
end

# Models a hypothetical dashboard page
class DashboardPage < WebPageState
end
```

### Model transitions for your states (as applicable)

Once you have two or more states drawn up, and you've defined architecture and mapped it to behaviors, you can model the connections between those states. In Ladon, you do this by encoding outbound **transitions** on the source state via the class-level method `self.transitions`.

Example:

```ruby
# Models a hypothetical login page
class LoginPage < WebPageState
  # implementation code here, modeling the architecture of this state
  # in a web app example such as this, you might follow the "page object" design pattern

  # Models the transitions this state can make to other states
  # MUST return a list of Ladon::Modeler::Transition instances.
  def self.transitions
    [
      Transition.new do |transition|
        transition.
      end
    ]
  end
end
```

# Automations

---------------------------------------

**Next:** [Running Ladon](running-ladon) 