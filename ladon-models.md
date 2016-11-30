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

Since our code is guaranteed to be an accurate representation of our software, we should be able to use that code to reason about our software. Yet we are constantly turning out untested, undocumented, broken products...why? Ladon is based on the belief that we all engage in a practice we're terming **lossy coding**.

> Our ability to correctly understand and reason about something is directly tied to the quality of the model that we build for it.

*The low quality of our software implies a symmetrically low quality of our code.* Every aspect of a piece of software is the result of its code, but this doesn't mean that we're explicit in codifying those aspects. We often take the lazy route, leaving various aspects of the product implicit based on other code we've already written. The problem with this approach is that we surrender knowledge and control to the model itself: any change to the model can mean a change to one of those implicit components, even if that's not what we intended!

This is why we have difficulty reasoning about and maintaining software over time: it's too hard to think and reason about our code. So where should we start looking to fix this?

### Architecture Modeling

One thing we tend to leave implicit: architecture. Tools such as [UML](https://en.wikipedia.org/wiki/Unified_Modeling_Language) exist to document software architectures, because we so rarely codify them. Though better than nothing, these tools have met with limited success and serious concerns about their usefulness. By the time we complete a UML model, it is invalidated by changes to the code.

With this approach, we will **always** end up in this situation. **Every piece of code is the authoritative source of knowledge regarding the software it produces.** The code is the ground truth; *every* part of it is a *fact* of the product, a fundamental aspect that cannot be invalidated. It is **always** true, and can always be trusted to be accurate to the product it generates. If the code changes, the product changes to match it.

This is in contrast to all things living outside of the code model, such as this UML-style architecture documentation. Such solutions suffer in practice because they are not integrated with the model it documents, and is therefore subject to every form of "out-of-sync" failure imaginable. Anything we create that knows something about our product without deriving that knowledge from the model reduces to mere conjecture.

This applies to documentation and testing, as well. If we don't codify our feature set architecture, we don't have a "language" to describe those features, so our end-to-end tests can't speak it like unit tests speak the "languages" of our units. How can we expect to write an end-to-end test, if we don't have an end-to-end model?

In short, this is the whole point: "lossy coding" is not only a lazy practice, but also a detrimental one. This is what Ladon modeling is all about: giving us the tools to codify our architectures so they can be leveraged for sustainable, effective reasoning about the software we create.

## What are Ladon Models?

Ladon establishes an approach to top-down software system design, as opposed to the bottom-up approach that is currently commonplace. Since we rarely codify architectures, Ladon is an attempt at creating a language for doing so. 

### Graphical Representations

From a modeling perspective, every software is a graph - the code we write forms a system of connected things. Look no further than *UML* and *asm* for proof: the former is a language that relies heavily on graphical representations for describing high-level software system architectures, while the latter is low-level machine code that is typically visualized as a graph.

#### Object Oriented

Since Ladon is implemented in Ruby, Ladon's graph implementation takes advantage of the language's OOP design. Ladon Graphs use `Class` instances as the 

#### Actionable

**Utility** is what sets Ladon apart from UML and other system design and modeling tools -- where static diagrams provide no functionality or stability, Ladon-style models can provide both! By implementing architectures as part of the software's code, we can integrate the units of code with the architectures that they implement. This solves the maintainability and correctness limitations that non-integrated architecture descriptions suffer from, but it also gives us one more superpower: *we can execute these models.** We create not only a language describing our architectures, but also a structured means by which we can perform actions based on that language.

In our case

Consider one type of architecture you might represent graphically: the **feature architecture.** When we think about the features of software, they form *workflows*: perform some action, after which you will be able to take another action, and so on. This description maps well not just to a 

