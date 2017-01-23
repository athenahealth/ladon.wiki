# Ladon Philosophy

Software is **complicated**. We and our users can agree upon that, but that is sadly often where our agreement ends. We can rarely find common ground on fundamentals such as *what it does*, *how it works*, and even *whether it works.* 

This doesn't appear to be rooted in any lack of talent, drive, or passion on the part of software creators. This predicament must then be caused by some breakdown in our processes. The idea that we need to improve how we work isn't new: software development methodologies such as **Agile** and **Scrum** are pervasive in our industry. However, the conflict between software creator and consumer persists.

Enter **Ladon**, which attempts to address one major issue: how we construct and maintain our software is fundamentally flawed, to the point where we cannot feasibly reason about and work with the software we create. Our inability to comprehend, understand, and control our software is the root cause of countless quality and functional deficiencies in that software.

## The Symptoms

There's no point in trying to point out a problem if you don't have any evidence that the problem exists. I don't think any reasonable person in our industry would claim our software is perfect, but consider the wealth of flaws and issues we send downstream to our users:
* Bugs
* Security vulnerabilities and breaches
* Undocumented and confusing UX
* Rapid, unpredictable, and often significant UX-breaking changes
* Slow, overburdened, and/or ineffective customer support

These problems are cornerstones of the software consumption experience -- even in the case of "pop software."

## The Root Cause

It is our responsibility to write not only testable code, but also testable products. If we create software and we cannot reason about it and prove its quality in end-to-end contexts, then we have not written good software, and we cannot claim we have solved the problem we are trying to address. 

Why should those issues listed above ever reach our users? We create the software, we deploy it, we maintain it, and in many cases, we charge for it. It is our responsibility to know that the software is safe, secure, performant, and effective. Despite this being the obvious "right thing to do", [even the biggest in our industry prefer to pass on this part of the job](https://testing.googleblog.com/2015/04/just-say-no-to-more-end-to-end-tests.html).

## The Problem We Must Solve

As Google claims in the above post, end-to-end testing is hard to do well. However, the post does not seem interested in figuring out how to address the challenges that make this type of testing difficult. Instead, it quickly attempts to make the following argument:

> The True Value of Tests: A failing test does not directly benefit the user. [...] A bug fix directly benefits the user

This frame of mind is **the problem we must solve.** 

The **true** value of a test is the knowledge you gain from running the test. What Google has identified is a set of common challenges to **realizing** the value of that knowledge: 
- **flaky tests**, which result in partial or incorrect knowledge
- **slow feedback loops**, which reduce our ability to act on knowledge in a timely manner
- **maintainability problems**, which reduce the ROI proposition of testing for the business

When these challenges are not solved well, they result in ineffective tests that don't surface valuable knowledge. However, refusing to test because your tests are flawed is like refusing to drink water because because your cups and pipes leak: that goal still has value, you just haven't built for yourself the means to achieve it. 

To put it bluntly: either your product is testable and your tests suck, or you have an untestable product. The responsibility for addressing these challenges lies with us, not with our users. 

## Our Solution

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