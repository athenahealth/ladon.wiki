This page is a crash course in the design of Ladon's `Modeler` and `Automator` components.

## Design Overview: `Modeler`

We can use `Modeler` to build **models** of our software.

### What is a Ladon "Model"?

A Ladon **model** is a codification of the structure and behavior of a software system. As a user might ask, "What does it do, when can it do it, and how can it do it?" A Ladon model answers all of these questions, and actually becomes a tool through which you can interact with the software it models.

#### Graphs / Finite State Machines

[All code forms a graph at runtime](https://en.wikipedia.org/wiki/Control_flow_graph); Ladon believes that software **systems** also form a graph. This is [not a new idea](https://en.wikipedia.org/wiki/UML_state_machine), but is one that Ladon expands upon significantly.

> What does [the software] do, when can it do it, and how can it do it?

If we look at the software like a user, we realize that the software is simply a **finite state machine**:
- Each **state** represents a set of features that the software can currently perform
- Each **transition** represents a rule that dictates when and how to move from the current state to another state

#### Object Oriented

When such a model is "at rest", it forms a *graph*; when we *use* the model to do something, it becomes a *finite state machine*.

Ladon is implemented in Ruby, so it takes advantage of Ruby's object-oriented design: states and transitions in Ladon models are described as **classes**. This approach gives Ladon users great flexibility in designing their models and capturing system behaviors. When you "power on" your Ladon model, these classes are instantiated into objects that are best positioned to interact with your software.

-----------------------------------------------------------

## Design Overview: `Automator`

This page discusses the Ladon approach to automation.

### What is a Ladon "Automation"?

Automation is the process of reducing the need for manual involvement in performing an activity. In other words, it is the process of operating something automatically, without requiring human intervention. In context of software, automation is the process of teaching a computer how to do something without a user controlling it. There are many classes of automation upon which we rely in software development, such as automated testing and automated deployment. 

**What does it mean to be an automation?**

We don't automate for the sake of automating; rather, we automate to realize some purpose. In our context, an automation is simply a process by which a computer can manipulate software. In some cases, this involves *working with the software product*, while in others it entails *working with its code.* In every case, this is the definition of the automation's purpose: *"What are we trying to accomplish?"* The process involves planning how to prepare to perform the automation and how to observe the automation.

This is ultimately Ladon's opinion on automation: there are classes of automation, and every automation entails both *working with a subject* (typically a software product or its code) and *observing the consequences of the automation.*

## Ladon Automations

We have two problems to solve: 
1. How to structure behavioral automation
2. How to structure behavioral analysis

The Ladon framework creates an approach to building automations that mirrors that fundamental structure:

- **Object Oriented**: Since automations fit well into classes, Ladon defines `Automation` as a Class
- **Explicitly Configured**: Every `Automation` requires a configuration object for instantiation. This is tracked so we know exactly what external configuration the automation was spawned with.
- **Observable**: Every Ladon `Automation` has has built-in tools to record observations as it runs. Specifically, it has a:
  - **Message Logger**: to record and classify text messages capturing knowledge about what happened during execution
  - **Timer**: to record the time that elapses while carrying out any activity within the automation
  - **Data Log**: to record data and data structures that may be relevant for review
  - **Assertions API**: to codify the expected behaviors of the automation, and to determine whether or not those behaviors are correct via observation
- **Continuous Results**: Every `Automation` has a result, at all times -- has it failed in some way, has it accumulated any data during operation? Ladon `Automation` instances can always answer this question with an object representing the current result set.
  - The **result** includes all of the timer, message log, and data log entries

### Phase-based Design

Through the above design, we have a paradigm for creating `Automation`s and handling the empirical observation requirements they involve. This leaves us with the responsibility of capturing the behavior we want to automate.

Ladon believes that every automation consists of discrete **phases** of operation, each phase having a purpose it is trying to fulfill. For this reason, Ladon `Automation`s codify their phase plan and implement those phases. When an automation is executed, these phases are triggered in the order explicitly defined within the Automation. This affords us the ability to specify a concrete automation plan that is easy to reason about and follow.

Once you've defined the phases of your `Automation`, you must implement those phases. In general, you can do anything you want in these phases -- the entirety of the Ruby programming language (as well as any Ruby gems you've installed) are available to you.

### Model-based Automation

While you *can* do anything you want when implementing the phases of your `Automation`, that doesn't mean you should do so haphazardly. When automating software, people regularly run into issues where that automation becomes extremely unmaintainable -- [often to the point where the automation is just abandoned!](https://testing.googleblog.com/2015/04/just-say-no-to-more-end-to-end-tests.html)

This problem is why Ladon has you create models to solve that "lossy coding" problem! As we described in the *Modeling Overview*, the authoritative source of knowledge regarding a piece of software is its model. Since the model is the best way to reason about the system, and *using* the system is just a form of reasoning, Ladon encourages you to script your automations by **using** the Ladon finite state machine model of the software!

Because your model exposes a language for speaking and reasoning about the software, and because that language translates into actions, these model-based automations are more maintainable! The automation no longer needs to know **how** to do something -- it only needs to know **what** it is trying to do, and the model knows how to translate that "what" into the "how". This is why we need models to solve the "lossy coding" problem -- the less the automation needs to know about the thing it is automating, the less you have to keep up-to-date as the model changes.

### Noise-reductive Automation

People also have problems getting valuable results out of their automations -- [often to the point where the automation is just abandoned!](https://testing.googleblog.com/2015/04/just-say-no-to-more-end-to-end-tests.html) As an automation involves more components, moving parts, and knowledge, it also has more complexity. Often, the majority of that complexity is external to what the automation "cares" about: that goal it is actually trying to accomplish. 

Despite not being "important" to what the automation is trying to do, it is still part of the system that serves as the medium for the automation, and thus can still interfere with or break that automation! For example, you might write an end-to-end test to verify a web app's login feature. A **real** failure would occur when valid credentials do not result in a successful login after clicking the "login" button; an example of **noise** would be the inability to view the login page because the web server is down.

Being able to differentiate this "noise" from true failures is critical to deriving value from automation. Ladon provides a mechanism for this in the form of the **Assertions API** included within every Ladon `Automation`. When an automation executes asserted code, any failure in executing that code will cause Ladon to mark the automation's result as a **FAILURE.** Contrast this with any breakage in non-asserted code: Ladon will mark the automation's result as an **ERROR**. As long as you assert the success of the "truly important" aspects of the automation, you will be able to easily distinguish "flaky results" from "failures".

**Note:** obviously, it is still possible that flakiness may occur WITHIN asserted code. Unfortunately, there is nothing Ladon can do about this: you control the environment the software exists within, and as such, it falls on your shoulders to create reliable automation environments.