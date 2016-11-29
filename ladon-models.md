# Ladon Modeling Overview

This page discusses why and how Ladon encourages you to model your software.

## What is modeling?

How do we come to comprehend and work with things that we didn't create and don't understand?

We constantly utilize and hone our **modeling skills**, whether we are conscious of it or not! We build a model of something (let's call it the **subject**). Each model enables us to reason about its subject, so that we may better understand the subject's design and behavior. 

There are multiple media for representing models:
* Mental (e.g., the "electron cloud" model of the atom)
* Electronic (e.g., a web-based atom simulator)
* Physical (e.g., a scaled physical model of an atom)

In the examples above, none of the models are a real atom, but they help us to comprehend atoms anyway.

There's one major drawback to modeling: *our ability to correctly understand and reason about something is directly tied to the quality of the model that we build for it.* Any inaccuracy, omission, or deviation between the model and its subject is a weakness that impairs the quality and depth of the knowledge we can gain from the model. It is critical to be highly skilled at modeling and to review continually the quality and accuracy of our models.

## Modeling and Software Development

We write code from which we derive a usable software product. If the product is a derivative of the code, and the product is the end goal, what does that make our code? **A model!** For many readers, that's probably obvious. The code we write is itself a model of the software system it eventually produces. 

Software development is simply the practice of creating something *by first creating a model of how it should be understood.* Because our code is a model of the software it produces, it follows that we should be able to reason about that software via the code. So far, this makes sense: when we want to improve a software product, we determine where and how to modify our code model, and make changes that cause updates to the derived system.

At a fundamental level, software development **is** the practice of modeling. If we're already modeling, then what is Ladon encouraging us to model?

### "Lossy Coding"

Ladon is based on the belief that we all engage in a practice we're terming **lossy coding**.  We must come to terms with one simple fact: *the low quality of our software implies a symmetrically low quality of our code.*

We create every aspect of our software, so we also control our ability to reason about that software. Yet we constantly turn out untested, undocumented, broken products, often because it is "too hard" to effective and thoroughly test them. If we are truly unable to reason about our software and prove that it is correct, functional, and performant, then the quality of our model must not be sufficient for such testing and reasoning.

> Our ability to correctly understand and reason about something is directly tied to the quality of the model that we build for it.

Many aspects of a product are made or left implicit, rather than being explicitly codified in the model. Since our product is derived from our model, such implicit model components are as important as the rest of code: if any of those implicit components are broken, the product is likely broken too. The difference between implicit and explicit features is that it is much more difficult to understand and reason about those implicit aspects, and we are thus far more likely to break them or misunderstand them. We're even more likely to forget that they exist at all!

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