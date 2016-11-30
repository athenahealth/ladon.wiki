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

Since our code is guaranteed to be an accurate representation of our software, we should be able to use that code to reason about our software. Yet we are constantly turning out untested, undocumented, broken products...why is that? If we are unable to reason about our software and prove that it is correct, functional, and performant, then the quality of our model must not be sufficient for such testing and reasoning.

> Our ability to correctly understand and reason about something is directly tied to the quality of the model that we build for it.

In other words, *the low quality of our software implies a symmetrically low quality of our code.* Ladon is based on the belief that we all engage in a practice we're terming **lossy coding**. Every aspect of a software product is the result of its code, but this doesn't mean that we're explicit in codifying those aspects. In many cases, we take the lazy route, leaving certain aspects of the product implicit based on other code we've already written. 

The simplest example is the **feature set** of the software: you can write software that allows the user to do something without ever explicitly codifying that the software *can perform* that feature.

The problem with this approach is that we've surrendered knowledge and control to the model itself. In this paradigm, any change to the model can mean a change to one of those implicit components; because we never explicitly codified those implicit features, we can never be sure when we have changed them. This is problematic in those cases where you **don't** want to change them; ever made a code modification that "broke" a feature? Case in point.

For example, every software product has features it exposes to its users -- but we rarely describe those features in our model. Instead, we just "know" the features exist because we've written code that makes the software expose those features.


Since our product is derived from our model, such implicit model components are as important as the rest of code. If any implicit components are broken, the product is likely broken too. These implicit components are problematic, because they are more difficult to understand and reason about, and we are thus far more likely to break them or misunderstand them. We're even more likely to forget that they exist at all!

Perhaps the most common and problematic implicit feature of our models: **architectures.** 

### Architecture Modeling

All software has architecture. Tools such as [UML](https://en.wikipedia.org/wiki/Unified_Modeling_Language) exist to document software architectures, because we so rarely codify them. Though better than nothing, they have met with limited success and serious concerns about their usefulness. By the time we complete a UML model...it is invalidated by changes to the code model. This becomes a never-ending cycle of cat-and-mouse between work to improve a product and work to document it. 

With this approach, we will **always** end up in this situation.

Because the software product is derived from code, **the code model is the authoritative source of knowledge regarding the software it produces.** It is the ground truth; *every* part of it is a *fact* of the product, a fundamental aspect that cannot be invalidated. It is **always** true, and can always be trusted to be accurate to the product it generates. If it changes, the product changes to match it.

This is in contrast to all things living outside of the model, such as UML-style architecture documentation. UML suffers in practice because it is not integrated with the model it documents, and is therefore subject to every form of "out-of-sync" failure we can imagine. *Anything we create that knows something about our product without being an integral part of the model, reduces to mere conjecture.* 

This is the reason for difficulty in creating quality documentation and end-to-end style tests: user-facing documentation and workflow testing are essentially architecture-level challenges. We have great tooling for writing unit tests, and documenting units, so why don't we have similar quality tools for documenting and testing the overall product? 

Simply put, it's because our code model is incomplete. Our product architectures are left implicit, so we are unable to document those architectures similar to how we document individual functions and units. We don't have a "language" of our architecture, so our end-to-end tests can't speak it like unit tests speak the "languages" of our units.

Tests and documentation should be treated as part of the product's ecosystem. This means we **cannot** create them independent from the model and expect them to be correct or sustainable with regards to the model -- it's just not realistic. 

This is what Ladon modeling is all about: giving us the tools to codify our architectures so they can be leveraged for sustainable, effective reasoning about the software we create.