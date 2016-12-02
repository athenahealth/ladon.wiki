# Ladon Modeling Overview

This page discusses why and how Ladon encourages you to better model your software.

## What is modeling?

We build models of a subject to help us think about that subject. Each model enables us to reason about its subject, so that we may better understand the subject's design and behavior. 

There are multiple media for representing models:
* Mental (e.g., the "electron cloud" model of the atom)
* Electronic (e.g., a web-based atom simulator)
* Physical (e.g., a scaled physical model of an atom)

These models are not actually atoms, but they help us to comprehend atoms anyway.

There's one major modeling caveat to understand: *our ability to correctly understand and reason about a subject is determined by the quality of the models that we build for it.* Any inaccuracy, omission, or deviation between the model and its subject is a weakness that impairs the quality and depth of the knowledge we can gain from the model. We'll come back to this in a bit.

## Modeling & Software Development

Fundamentally, software development *is* the practice of modeling: we write code that produces software. The code **is a model** of the software it produces, and coding is simply the practice of creating something *by first creating a model of how it should be understood.*

Our code models are unique in one important way: **they are inherently "correct."** This is due to the nature of the relationship between the model and its subject. In most cases the model is separate from its subject, having been created to represent some system that already exists. However, in our case, the software subject **does not exist** without the code model -- in fact, the subject is derived directly *from* our code. There is a symbiotic relationship between code and product that guarantees that every component of our model is accurate and trustworthy.

You may be wondering, "If we're already have such wonderful models, what is Ladon modeling about?"

### "Lossy Coding"

Since our code is guaranteed to be an accurate representation of our software, we should be able to use that code to reason about our software. Yet we are constantly turning out untested, undocumented, broken products...why? 

> Our ability to correctly understand and reason about something is directly tied to the quality of the model that we build for it.

The low quality of our software implies a symmetrically low quality of our code. Ladon is based on the belief that we all engage in a practice we're terming **lossy coding**: every aspect of a piece of software is the result of its code, but this doesn't mean that we're explicit in codifying those aspects. We often take the lazy route, leaving various aspects of the product implicit based on other code we've already written. 

The problem here is that we surrender knowledge and control to the depths of model itself: any change to the explicit aspects of the model can mean a change to one of those implicit components, even if that's not what we intended! Besides making our development process prone to "accidents", it is also why we have difficulty reasoning about and maintaining software over time: it's too hard to think about our code, because so much of it is hidden. 

Because of realities like developer turnover and long product lifecycles, these implicit features inevitably shift from "things we know" at the time of writing the code to "things we have to discover" when later reading or maintaining the code. This is "lossy" because the code **is** our knowledge about the product: when that knowledge isn't obvious and explicit, we have lost control and visibility into it, and thus our ability to clearly and easily reason about it.

So where should we start looking to fix this?

### Architecture Modeling

One thing we tend to leave implicit but shouldn't is **architecture**. Tools such as [UML](https://en.wikipedia.org/wiki/Unified_Modeling_Language) exist to document software architectures, because we so rarely codify them. Though better than nothing, these tools have met with limited success and serious concerns about their usefulness. By the time we complete our UML model, it is invalidated by changes to the code.

With this approach, we will **always** end up in this situation. **Every piece of code is the authoritative source of knowledge regarding the software it produces.** The code is the ground truth; *every* part of it is a *fact* of the product, a fundamental aspect that cannot be invalidated. It is **always** true, and can always be trusted to be accurate to the product it generates. If the code changes, the product changes to match it.

This is in contrast to all things living outside of the code model, such as this UML-style architecture documentation. Such solutions suffer in practice because they are not integrated with the model it documents, and is therefore subject to every form of "out-of-sync" failure imaginable. Anything we create that knows something about our product without deriving that knowledge from the model reduces to mere conjecture.

This applies to documentation and testing, as well. If we don't codify our feature set architecture, we don't have a "language" to describe those features, so our end-to-end tests can't speak it like unit tests speak the "languages" of our units. How can we expect to write an end-to-end test, if we don't have an end-to-end model?

In short, this is the whole point: "lossy coding" is not only a lazy practice, but also a detrimental one. This is what Ladon modeling is all about: giving us the tools to codify our architectures so they can be leveraged for sustainable, effective reasoning about the software we create.

## What are Ladon Models?

Ladon establishes an approach to top-down software system design, as opposed to the bottom-up approach that is currently commonplace. Ladon's opinion is that the "top level" of a software's architecture is the description of the features it exposes and the conditions under which those features are available. 

In other words, Ladon models are a means to capture the essence of the software. Let's call this a **feature architecture**, for lack of awareness of a better term. 

As a user might ask, "What does it do and when can it do it?"

### Graphical Representations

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

---------------------------------------

**Next:** [Ladon Automation Overview](ladon-automations) 