This page is a crash course in the design of Ladon's `Modeler` and `Automator` components.

## Design Overview: `Modeler`

We can use `Modeler` to build **models** of our software.

### What is a Ladon "Model"?

A Ladon **model** is a codification of the structure and behavior of a software system. As a user might ask, "What does it do, when can it do it, and how can it do it?" A Ladon model answers all of these questions, and actually becomes a tool through which you can interact with the software it models.

#### Graphical Representation / Finite State Machine

[All code forms a graph at runtime](https://en.wikipedia.org/wiki/Control_flow_graph); Ladon believes that software *systems* also form a graph. This is [not a new idea](https://en.wikipedia.org/wiki/UML_state_machine), but is one that Ladon expands upon significantly.

If we look at the software like a user, we realize that the software is simply a **finite state machine**:
- Each **state** represents a set of features that the software can currently perform
- Each **transition** represents a rule that dictates when and how to move from the current state to another state

#### Object Oriented

When such a model is "at rest", it forms a *graph*; when we *use* the model to do something, it becomes a *finite state machine*.

Ladon is implemented in Ruby, so it takes advantage of Ruby's object-oriented design: states and transitions in Ladon models are described as **classes**. This approach gives Ladon users great flexibility in designing their models and capturing system behaviors. When you "power on" your Ladon model, these classes are instantiated into objects that are best positioned to interact with your software.

-----------------------------------------------------------

## Design Overview: `Automator`

We can use `Automator` to build **automations** that drive our software.

### What is a Ladon "Automation"?

In Ladon, the term **automation** maps to its literal definition: *the method of making a machine, a process, or a system work without being directly controlled by a person.* By this definition, a large swath of use cases can be defined as Ladon automations, such as:
- Automated Testing (e.g., E2E, performance, load, penetration, etc)

In short, an automation is a script that consumes some software. A Ladon automation is a specification of something to do, as well as any analysis that should occur while the automation happens.

#### Observable

Let's expand on that last thought: *[...] as well as any analysis that should occur while the automation happens.* Every Ladon `Automation` has has built-in tools to record observations as it runs. Specifically, it has a:
  - **Message Logger**: to record and classify text messages capturing knowledge about what happened during execution
  - **Timer**: to record the time that elapses while carrying out any activity within the automation
  - **Data Log**: to record data and data structures that may be relevant for review
  - **Assertions API**: to codify the expected behaviors of the automation, and to determine whether or not those behaviors are correct via observation
  - **Continuous Result**: Every `Automation` has a result, at all times -- has it failed in some way, has it accumulated any data during operation? Ladon `Automation` instances can always answer this question with an object representing the current result set.

#### Object Oriented

As with Ladon models, Ladon automations are defined as classes. When executed, you create and execute an instance of your automation class. The nature of automation lends itself nicely to the OOP world - for example, there may be whole classes of automation (e.g., E2E, performance, load, penetration, etc.)

#### Explicitly Configured

Every `Automation` requires a configuration object for instantiation. This is tracked so we know exactly what external configuration the automation was spawned with, helping us better isolate the external input required to complete any given automation. Ladons *Flag* system helps you track and understand the external inputs required to make your `Automation`s go.

#### Phase-based Design

Ladon believes that every automation consists of discrete **phases** of operation, each phase having a purpose it is trying to fulfill. For this reason, Ladon `Automation`s codify their phase plan and implement those phases. When an automation is executed, these phases are triggered in the order explicitly defined within the Automation. This affords us the ability to specify a concrete automation plan that is easy to reason about and follow.

#### Noise Reductive

For various reasons, your automation is likely to fail to run to completion at some point. Often, these reasons are external to what your automation is trying to accomplish. This is known as "noise": something that isn't the focus of your automation breaks, preventing it from working correctly. Without a way to filter through this noise, it can make identifying true failures harder.

Ladon automations provide a framework for explicitly defining anticipated failure cases, which serves as a foundation for separating "true" failures out from the noise.

#### Model-based Automation

**This is the most important section on this page!**

Everything this page has detailed about **automations** thus far is exposed directly in a single class, so that you can use Ladon for its `Automator` features without the heavy weight of the modeling aspect on top of it. This is for convenience: while you *can* do anything you want when implementing an **automation**, that doesn't mean you should do so haphazardly. 

When automating software, people regularly run into issues where that automation becomes extremely unmaintainable -- [often to the point where the automation is just abandoned!](https://testing.googleblog.com/2015/04/just-say-no-to-more-end-to-end-tests.html) By building your automations such that they work through a model, those automations will be more reliable and sustainable than their non-model-based alternatives.

-------------------------

**Next:** [read the "writing Ladon" overview](writing-ladon). 
