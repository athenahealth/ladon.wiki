# Ladon Modeling Overview

This page discusses why and how Ladon encourages you to model your software.

## What is modeling?

How do we come to comprehend and work with all of these things we didn't make and 

The answer is this: humans constantly utilize and hone **modeling skills**, whether we are conscious of it or not! We build a model of something (let's call it the **subject**). Each model enables us to reason about its subject, so that we may better understand the subject's design and behavior. 

There are multiple media for representing models:
* Mental (e.g., the "electron cloud" model of the atom)
* Electronic (e.g., a web-based atom simulator)
* Physical (e.g., a scaled physical model of an atom)

In the examples above, none of the models are actually an atom, but they all help us learn about atoms and see how they work. 

However, modeling has a major weakness: *our ability to correctly understand and reason about something is directly tied to the quality of the model that we build for it.* Any inaccuracy, omission, or deviation between the model and its subject is a weakness that impairs the quality and depth of the knowledge we can gain from the model.

It is important to be highly skilled at modeling and to review continually the quality and accuracy of our models.

## Modeling and Software Development

Modeling and software development have a special relationship. Unlike most situations, in which we reactively model an existing system that we don't understand, software development is the process of creating a new **subject** for others to consume. Software developers are not trying to model a system, they are trying to create one.

However, software developers are still creating models. Think about this: we write code from which we derive a software product that can be used to do **something**. If the product is a derivative of the code, and the product is the end goal, what does that make our code? **A model!** That's right -- and for many readers, that's probably obvious. The code we write is itself a model of the system it eventually produces.

If our code is a model of the system it produces, it follows that we should be able to reason about that system via the code. This is obviously the case, right? When we want to improve a software product, we determine where and how to modify our code model, and make changes that cause updates to the derived system.

At a fundamental level, software development **is** the practice of modeling. So *if coding is modeling, then what is the point of Ladon modeling?*

### "Lossy Coding"

We must come to terms with one simple fact: *the low quality of our software implies a symmetrically low quality of our code.*

Since we construct and control every facet of our software and its use cases, we control our ability to reason about this software. We should be able to test our software and detect all of these problems. We should be able to create good documentation regarding our software and how to use it. Yet, problems clearly (and frequently) slip through our tests, when we even bother to do them -- remember, sometimes it is "too hard" to test our software! Since we are unable to reason about our software and prove that it is correct, functional, performant, and so on, the quality of our model must not be sufficient for these activities.

> Our ability to correctly understand and reason about something is directly tied to the quality of the model that we build for it.

Ladon is based on the belief that we all engage in a practice we're terming **lossy coding**. 

In short, our models rarely -- if ever -- capture *everything* they should about our products. Many aspects of a product are made or left implicit, rather than being explicitly codified in the model. Since our product **is** our model, such implicit model components are as important as the rest of code: if any of those implicit components are broken, the product is likely broken too. The only difference is that it is much more difficult to understand and reason about those implicit aspects, and we are thus far more likely to break them or misunderstand them.

Chief among the things we often leave implicit but shouldn't: **architectures.**

### Architecture Modeling

Tools such as [UML](https://en.wikipedia.org/wiki/Unified_Modeling_Language) exist to document software architecture. Though they're "better than nothing", they have met with limited success and serious concerns about their usefulness. Don't be mad at these tools -- this is not actually their fault! We rush to create UML models, and by the time you've completed them...they're completely invalidated by changes to the model. This becomes a never-ending cycle of cat-and-mouse between work to improve a product and work to document it. 

This will **always** happen, every time we try this. 

Every software product has architecture; since any product is derived from its code model, it stands to reason that the model itself actually establishes that product's architecture. Whether you have codified those architectures explicitly or not, they are there! **The model is the authoritative source of knowledge regarding your product.** It is the ground truth; *every* part of it is a *fact* of the product, an fundamental aspect that cannot be invalidated as it is a part of the model that generates the product. It is **always** true, and can always be trusted to be accurate to the product it generates. 

The UML approach is a good idea, but suffers in practice because it is not integrated with the model it documents, and is therefore subject to all forms of "out-of-sync" failures. The simple truth is this: *unless it is part of the model or derived directly from the model, it is nothing more than loosely related conjecture about the model.* This holds true for tests, documentation, and all other forms of understanding and reasoning about the product and its code.

Just as we unit test in the language of the model, we need to construct end-to-end tests in the language of the model. Just as we derive the product from the model, we need to derive the documentation from it as well. And, as it turns out, we need to explicitly codify our architectures in order to do so in a sustainable, maintainable, correct manner.
