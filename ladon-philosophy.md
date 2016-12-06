# Ladon Philosophy

Software is **complicated**. We and our users can agree upon that, but that is sadly often where our agreement ends. We can rarely find common ground on fundamentals such as *what it does*, *how it works*, and even *whether it works.* This doesn't appear to be rooted in any lack of talent, drive, or passion, so there must be a breakdown somewhere in our processes causing this predicament. 

The idea that we need to improve how we work isn't new. Software development methodologies such as **Agile** and **Scrum** are pervasive in our industry. However, the conflict between user and creator persists.

Enter the **Ladon philosophy**: how we construct and maintain our software is fundamentally flawed, to the point where we cannot feasibly reason about and work with the software we create. Our inability to comprehend, understand, and control our software is the root cause of countless quality and functional deficiencies in that software.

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

Why should these issues ever impact our users? We create the software, we deploy it, we maintain it, and in many cases, we charge for it. It is our responsibility to know that the software is safe, secure, performant, and so on. Despite this being the obvious "right thing to do", [even the biggest in our industry prefer to pass on this part of the job](https://testing.googleblog.com/2015/04/just-say-no-to-more-end-to-end-tests.html).

> Our inability to comprehend, understand, and control our software is the root cause of countless quality and usability breakdowns. 

It is our responsibility to write not only testable code, but also testable products. If we write software and we cannot reason about it and prove its quality in end-to-end contexts, then we have not written good software.

## The Problem We Must Solve

As Google's post claims, end-to-end testing is hard. However, the post does not seem interested in figuring out how to address the challenges that make this type of testing difficult. Instead, it quickly attempts to make the following argument:

> The True Value of Tests: A failing test does not directly benefit the user. [...] A bug fix directly benefits the user

This frame of mind is **the problem we must solve.** 

The **true** value of a test is the knowledge you gain from running the test. What Google has identified is a set of common challenges to **realizing** the value of that knowledge: 
- **flaky tests**, which result in partial or incorrect knowledge
- **slow feedback loops**, which reduce our ability to act on knowledge in a timely manner
- **maintainability problems**, which reduce the ROI proposition for the business

When these challenges are not solved well, they result in ineffective tests that don't surface valuable knowledge. However, refusing to test because your tests are flawed is like refusing to drink water because because your cups and pipes leak: that goal still has value, you just haven't given yourself the means to achieve it. To put it bluntly: either your product is testable and your tests suck, or you have an untestable product. The responsibility for addressing these challenges lies with us, not with our users. 

## Our Solution

Ladon is designed to help us take better control of our software development processes. It is intended to let us address the gaps in the explicit codification of our software architectures. By rectifying these lapses in our software structures, we can improve our ability to understand and reason about our overall software products. This will enable us to create more maintainable and reliable software implementations.

The Ladon framework consists of two components:
* `Modeler` establishes an approach to codifying architecture in the form of **graph models**
* `Automator` establishes an approach to scripting automated interaction with software via architecture models created using `Modeler`

The codification of our architecture(s) will give us a "native language" to use when talking and reasoning about these complicated software systems we design. The automations we script through these architectures will be stronger and more reliable for it. The end goal is better software, through explicit architecture design that enables us to truly "know" our products.

---------------------------------------

**Next:** [Ladon Modeling Overview](ladon-models) 