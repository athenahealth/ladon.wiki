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

However, modeling has a major weakness: *our ability to correctly understand and reason about something is directly tied to the quality of the models that we build.* Any inaccuracy, omission, or deviation between the model and its subject is a weakness that impairs the quality and depth of the knowledge we can gain from the model.

It is important to be highly skilled at modeling and to review continually the quality and accuracy of our models.

## Modeling and Software Development

Modeling and software development have a special relationship. Unlike most situations, in which we reactively model an existing system that we don't understand, software development is the process of creating a new **subject** for others to consume. Software developers are not trying to model a system, they are trying to create one.

However, software developers are still creating models. Think about this: we write code from which we derive a software product that can be used to do **something**. If the product is a derivative of the code, and the product is the end goal, what does that make our code? **A model!** That's right -- and for many readers, that's probably obvious. The code we write is itself a model of the system it eventually produces.

If our code is a model of the system it produces, it follows that we should be able to reason about that system via the code. This is obviously the case, right? When we want to improve a software product, we determine where and how to modify our code model, and make changes that cause updates to the derived system.

At a fundamental level, software development **is** the practice of modeling. So *if coding is modeling, then what is the point of Ladon modeling?*

### "Lossy Coding"

We must come to terms with one simple fact: *the low quality of our software implies a symmetrically low quality of our code.*

Since we construct and control every facet of our software and its use cases, we control our ability to reason about this software. We should be able to test our software and detect all of these problems. We should be able to create good documentation regarding our software and how to use it. Yet, problems clearly (and frequently) slip through our tests, when we even bother to do them -- remember, sometimes it is "too hard" to test our software! Since we are unable to reason about our software and prove that it is correct, functional, performant, and so on, the quality of our model must not be sufficient for these activities.

> Our ability to understand and reason about something correctly is directly tied to the quality of the models that we build.

Ladon is based on the belief that we engage in a practice we're terming **lossy coding**. In short, our models rarely capture *everything* about our products; many aspects of a product are made or left implicit, rather than being explicitly codified into the model. This is problematic, as it introduces fragility into our model; if something is not made explicit in our model, how can we ensure we are not breaking that component of our model?

Another way to look at this: our code model **is** the ground truth about our product
