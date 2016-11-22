# Ladon Philosophy

If there's one thing we and our users agree upon, it is that software is **complicated**. Sadly, that is often where the agreement ends; we rarely can find common ground on fundamental facets such as *what the software does*, *how it works*, and even *whether it works.*

This isn't for any lack of desire and effort on either side, so there must be a breakdown somewhere in our processes. The idea that we need to improve how we work isn't new: software development methodologies such as **Agile** and **Scrum** are pervasive in our industry. Yet the conflict between user and creator persists.

**The Ladon Philosophy**: how we *construct and maintain* our software is fundamentally flawed, to the point where we cannot feasibly reason about and work with the software we create. Our inability to comprehend, understand, and control our software is the root cause of countless quality and usability breakdowns. 

## The Problem

We who create software need to accept a hard truth: our industry prioritizes revenue over result. Look no further than the aforementioned methodologies businesses frequently adopt: we hear a lot about "moving faster", reducing feedback loops, and iterating faster to get more features and new products into the hands of users. 

Moving faster isn't inherently evil or wrong, but agility is meaningless in the face of such mediocre results. How fast do we really want to be at generating software our users don't like? When the car starts fishtailing, the answer is not to speed up; it is critical to realize that you were *probably moving too fast in the first place.* Businesses in our industry love to create philosophies and mission statements and catchphrases that emphasize how much love we have for our users, but no one is particularly keen on putting their money and their mouths in the same location.

**We need to move smarter.**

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

As alluded to earlier, it's all about understanding the systems we write. Can you think of a reason why users should know about any of the listed symptoms before we do? Every last one of those issues is rooted in a lack of knowledge about our software; we **must** be able to reason about our software and determine these issues before they hit the users.

> Our inability to comprehend, understand, and control our software is the root cause of countless quality and usability breakdowns. 

The issues above aren't unique to software, by the way: planes, trains, and automobiles can also from any and all of the issues listed. What is the fundamental difference between the industries behind those products, and our own? Very simply put, it is that the "kiddie gloves" are off for those industries. The software industry is still in its relative infancy and is poorly understood by regulators and users alike, whereas each of these transportation industries are a hundred years or more older, and face stricter control and oversight.

**Don't believe me?** Consider the requirements to sell an automobile in the US: the manufacturer **MUST** design and build the vehicle and put it through crash safety tests. The tests MUST indicate the achievement of certain standards before the manufacturer can legally sell the vehicle. Now, consider our industry: crash testing is a type of end-to-end testing. The torchbearer of our industry, Google, released a blog post call [Just Say No to More End-to-End Tests](https://testing.googleblog.com/2015/04/just-say-no-to-more-end-to-end-tests.html). 

This post was published in April 2015. *This is recent guidance, not a relic from an ancient time past.* The post effectively argues that end-to-end testing is hard to do in a way that delivers actionable results, so we should instead focus on **unit testing**, which is faster, more manageable, and more practical. The problem here should be obvious to anyone: Google says we should do the software equivalent of foregoing crash tests because it is easier to make sure the wheels are in fact round.

It is obvious that we're missing something here. Google defenders will note that Google is really arguing that we should **limit** the amount of end-to-end testing we do, not do away with it entirely. The response to that is simple: *every feature you do not end-to-end test is a feature you have not bothered to know.* If you don't want to end-to-end test it, you should not write the feature, OR you should tell your users which features you've actually bothered to test. Let me know how either of those approaches works out for you.

## The Solution

What Google is really revealing in their blog post is a simple truism about software vendors: **we don't know anything about our products.**

Ladon is designed to help us take better control of our software development processes. It is intended to let us address the gaps in the explicit codification of our software architectures. By rectifying these lapses in our software structures, we can improve our ability to understand and reason about our products. This will enable us to create more maintainable and reliable software implementations. 