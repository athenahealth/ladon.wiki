This page is a crash course in the design of Ladon's `Modeler` and `Automator` components.

## Design Overview: `Modeler`

We can use `Modeler` to build **models** of our software.

### What are Ladon Models?

Ladon establishes an approach to top-down software system design, as opposed to the bottom-up approach that is currently commonplace. Ladon's opinion is that the "top level" of a software's architecture is the description of the features it exposes and the conditions under which those features are available. 

In other words, Ladon models are a means to capture the essence of the software. Let's call this a **feature architecture**, for lack of awareness of a better term. 

As a user might ask, "What does it do and when can it do it?"

#### Graphical Representations

If this **feature architecture** is truly the "top level" description of the software system, then it should appear similar in structure to the system itself. All software is a graph - the code we write forms a system of connected things. Look no further than *UML* and *asm* for proof: the former is a language that relies heavily on graphical representations for describing high-level software system architectures, while the latter is low-level machine code that is typically visualized as a graph.

It appears that the **feature architecture** maps nicely into a graphical format: the **nodes** describe the states the software can be in and the **edges** describe the ways the system can transition between those states.

#### Finite State Machines

When software is in a given state, it exposes a certain set of features to whomever or whatever is consuming the software. Further, when the consumer leverages one of the available features, the software may either remain in its current state, or transition into a new state.

Graphs, states, transitions...this should sound familiar: these terms fit the **finite state machine** concept perfectly! In fact, from the perspective of the consumer, the software **is a finite state machine.** [UML appears to have come to this conclusion as well!](https://en.wikipedia.org/wiki/UML_state_machine)

When a Ladon model is "at rest", it is a plain old graph: the model as it exists in code is no more than a graphical representation of the software it models. But we can execute code, so it stands to reason that we should be able to execute these models! In fact, Ladon provides the ability to harness a Ladon model and execute through it. When using this feature, the graph effectively becomes a finite state machine!

This feature of Ladon models is what sets Ladon apart from UML and other system design and modeling tools -- where static diagrams provide no functionality or stability, Ladon-style models can provide both! Ladon models establish not only a language for describing **feature architecture**, but also a structured means by which we can encode actions against that language.

**Note:** *because the distinction between graph and finite state machine is so blurred, Ladon uses the terms node/state and edge/transition are used interchangeably. Sorry about that.*

#### Object Oriented

Ladon is implemented in Ruby, so it takes advantage of Ruby's object-oriented design: states and transitions are described as **classes**. This approach gives Ladon users great flexibility in designing models and classifying various aspects of the feature architecture. For example, you can imagine there exist many varieties of both states (waiting, processing, locked, etc) and transitions (internal, weighted, two-way, etc).

 Only when a graph model is being **executed** is it a finite state machine, and so only in these circumstances is there an actual **instance** of a state. 

-----------------------------------------------------------

## Design Overview: `Automator`

This page discusses the Ladon approach to automation.

### What are Ladon Automations?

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