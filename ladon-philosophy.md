We and our users agree: software is **complicated**. Sadly, our agreements often end there - we can rarely find common ground on fundamentals such as *what it does*, *how it works*, and even *whether it works.* 

Enter **Ladon**, which identifies and addresses limitations in how we construct and maintain our software. These limitations reduce our ability to reason about and work with the software we create, causing countless quality issues and functional deficiencies in our software.

## The Symptoms

Consider the wealth of flaws and issues we send downstream to our users:
* Bugs
* Security vulnerabilities and breaches
* Undocumented and confusing UX
* Rapid, unpredictable, and often significant UX-breaking changes
* Slow, overburdened, and/or ineffective customer support

These problems are cornerstones of the modern software experience for users.

## The Root Cause

We are responsible for writing not only testable code, but also testable products. If we create software and we cannot prove its quality and correctness in end-to-end contexts, then we have not written good software, and we cannot claim we have solved the problem we are trying to address. [As evidenced by Google's advice](https://testing.googleblog.com/2015/04/just-say-no-to-more-end-to-end-tests.html), we aim to allocate a mere 10% of our testing strategy to testing our complete product. *No wonder we have bad software!*

## The Problem We Must Solve

As Google mentions in its advice, end-to-end (**E2E**) testing is hard because of some inherent challenges:
- E2E tests are slow
- E2E tests are unreliable
- E2E tests do not isolate failures

What we don't see in that blog post is an attempt at solving these challenges; instead, the it simply claims that "E2E is too hard, do unit tests instead." However, **unit tests and E2E tests are not alternatives, they are complements.** Each serves its own purpose, and tests the software at a different scope, looking for different types of issues.

Ultimately, the problem we must solve is **our broken mindset.** The *symptoms* mentioned above persist, so we must continue to improve how we test our stuff. 

## Our Solution

**Ladon** is built on a single core premise: *as engineers, we must attempt to resolve these difficulties, rather than giving up and shying away from them.* E2E testing seems like a really good idea, and **Ladon** is not willing to give up on that idea just because no one has figured it out yet.

Hard truth: our approach to writing software and testing it is broken and ineffective. We relegate the highest class of testing to the lowest status possible, railing against it because it doesn't seem to serve its purpose very well. As a result, we barely (if at all) test the software as a whole, but rather as a set of discrete parts. These separately tested parts give us a warm, happy feeling, but don't actually prove anything about the software we've written. The lack of all-encompassing tests for the software leads to a low quality software product.

This creates a vicious cycle. As the software quality sinks, the degree of difficulty in testing it increases dramatically; sound testing becomes more and more unattainable, and the quality of our software continues to plummet.

Ladon is an attempt to resolve this crisis, by establishing a simple two-part philosophy:
1. Your product **must** be tested as a complete system
2. Your software product and its tests form a symbiotic entity that is only as good as the weakest component

The Ladon framework allows us to better and more thoroughly define the architecture of our software systems. With more structured, complete definitions of our software, we can write better, more stable automations of that software (example: tests!). By using the Ladon framework, you will establish a paradigm for better understanding and reasoning about your software, thus enabling you to create more maintainable and reliable software!

The Ladon framework consists of two components:
* `Modeler` allows you to codify software structure, in the form of **graph-based models**
* `Automator` allows you to automate software using your `Modeler`-based models

We can leverage Ladon to create better software, and as a result, we can create better automation of that software.

---------------------------------------

**Next:** [Ladon Modeling Overview](ladon-models) 