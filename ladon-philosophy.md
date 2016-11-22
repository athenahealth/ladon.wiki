# Ladon Philosophy

If there's one thing we and our users agree upon, it is that software is **complicated**. Sadly, that is often where the agreement ends; we rarely can find common ground on fundamental facets such as *what the software does*, *how it works*, and even *whether it works.*

This isn't for any lack of desire and effort on either side, so there must be a breakdown somewhere in our processes. The idea that we need to improve how we work isn't new: software development methodologies such as **Agile** and **Scrum** are pervasive in our industry. Yet the conflict between user and creator persists.

**The Ladon Philosophy**: how we *construct and maintain* our software is fundamentally flawed, to the point where we cannot feasibly reason about and work with the software we create. Our inability to comprehend, understand, and control our software is the root cause of countless quality and usability breakdowns. 

## The Environment

We who create software need to accept a hard truth: our industry prioritizes revenue over result. Look no further than the aforementioned methodologies businesses frequently adopt. We hear a lot about "moving faster", reducing feedback loops, and iterating faster to get more features and new products into the hands of users. 

Moving faster isn't inherently evil or wrong, but agility is meaningless in the face of such mediocre results. How fast do we really want to be at generating software our users don't like or can't use? When the car starts fishtailing, the answer is not to speed up -- rather, it is critical to realize that you were *probably moving too fast in the first place.* 

Businesses in our industry love to create philosophies and mission statements and catchphrases that emphasize how much love we have for our users, but no one is particularly keen on putting their money and their mouth in the same location. We need to stop treating users as guinea pigs, and **we need to move smarter.**

## The Symptoms

There's no point in trying to point out a problem if you don't have any evidence that the problem exists. I don't think any reasonable person in our industry would claim our software is perfect, but consider the wealth of flaws and issues we send downstream to our users:
* Bugs
* Regressions
* Untested software
* Security vulnerabilities (and breaches!)
* Undocumented products and UX
* (Over)complicated products with too many features and options
* Rapid, unpredictable, and often significant UX-breaking changes
* Slow, overburdened, and/or ineffective customer support

These problems are cornerstones of the software consumption experience -- even in the case of "pop software."

## The Root Cause

Can you think of a reason why a user should know about any of the listed symptoms before the vendor? Every last one of those issues is rooted in a lack of knowledge about our software. We **must** be able to reason about our software and determine these issues before they hit the users.

The issues above aren't unique to software: planes, trains, and automobiles can also suffer from any and all of the issues listed. What is the fundamental difference between those industries and our own? It's simple: the "kiddie gloves" are off for those industries. The software industry is still in its relative infancy and is poorly understood by regulators and users alike, whereas each of these transportation industries are a hundred years or more older, and face stricter control and oversight.

> Our inability to comprehend, understand, and control our software is the root cause of countless quality and usability breakdowns. 

**Don't believe me?** Consider the requirements to sell an automobile in the US: the manufacturer **MUST** design and build the vehicle and put it through crash safety tests. The tests MUST indicate the achievement of certain standards before the manufacturer can legally sell the vehicle. Now, consider our industry: crash testing is a type of end-to-end testing. The torchbearer of our industry, Google, released a blog post call [Just Say No to More End-to-End Tests](https://testing.googleblog.com/2015/04/just-say-no-to-more-end-to-end-tests.html). 

This post was published in April 2015. *This is recent guidance, not a relic from an ancient time past.* The post effectively argues that end-to-end testing is hard to do in a way that delivers actionable results, so we should instead focus on **unit testing**, which is faster, more manageable, and more practical. The problem here should be obvious to anyone: Google says we should do the software equivalent of foregoing crash tests because it is easier to make sure the wheels are in fact round.

It is obvious that we, as an industry, are missing something here. Somehow, we're capable of knowing everything there is to know about the people using our software, but we *just can't seem to understand our software itself.* Google's rationalization of forgoing end-to-end testing reveals the underlying problem: we don't understand our software well enough to test it legitimately. And if we don't test the software, we can't know that it works, plain and simple.

## The Problem We Must Solve

Cutting to the chase: you've heard of writing testable code. What about writing testable products? As Google's post claims, end-to-end testing is hard. Why is that? We have not attempted to address this challenge; we have merely identified it and walked away from it.

Why shouldn't we be able to end-to-end test our software? End-to-end tests simulate the usage of the software:
* if you software is too flaky to test, it is probably too flaky to use. 
* if you can't maintain end-to-end test scripts, your users probably can't maintain their understanding of the product you're throwing at them. 
* if the tests take a long time to run, you either aren't scaling right, or you have excessively long workflows that real users are probably not going to persevere through.

Either your product is testable and your tests suck, or you have an untestable product. The truth lies somewhere in the middle: there is a symbiotic relationship between a software solution and its tests, where the limiting factor of test quality is the design quality of the solution itself. We see this as obvious at the "unit test" level: if your "unit" does not exist without integrations, it is of course going to be hard to unit test. There is nothing different about writing and testing the top-level of a software product.

To put this in simpler terms, your code is a **model** of your software solution. Unit tests leverage that model directly to speak the solution's "native language" and implement semantic tests. Consequently, the more complicated your code/model, the more complicated the relevant test will be.

Where unit tests are implementation-level tests, end-to-end tests are architecture-level tests. What is the model we use to write end-to-end tests? It turns out, we don't codify architecture! The notion that you *can* write these tests in such a language is almost entirely unprecedented, for one super simple reason: **we don't write architecture; we let architecture arise implicitly from the implementation.**

Think about this for a second: we implement solutions, but we rarely codify the architecture. If you don't have your architecture codified, how can you express your tests in that non-existent model language? You can't, and this leads to end-to-end tests which are written in terms of the implementation or in terms of a DSL that is entirely disparate from the language your product exposes to your users, neither of which is a sustainable or reasonable solution.

## The Solution

Ladon is designed to help us take better control of our software development processes. It is intended to let us address the gaps in the explicit codification of our software architectures. By rectifying these lapses in our software structures, we can improve our ability to understand and reason about our products. This will enable us to create more maintainable and reliable software implementations.

The Ladon framework consists of two components: `Modeler` and `Automator`, and their names **are** semantically accurate:
* `Modeler` establishes an approach to building architecture models as **graph representations**
* `Automator` establishes an approach to scripting automated interaction with software via architecture models created using `Modeler`

The codification of our architecture(s) will give us a "native language" to use when talking and reasoning about these complicated software systems we design. The automations we script through these architectures will be stronger and more reliable for it. The end goal is better software, through explicit architecture design that enables us to truly "know" our products.