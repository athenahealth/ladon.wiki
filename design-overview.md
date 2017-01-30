This page is a crash course in the design of Ladon's `Modeler` and `Automator` components.

## Ladon Design: `Modeler`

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

## Ladon Automations