# Ladon Modeling Overview

Let's discuss what modeling is, and why Ladon encourages you to build better models!

## What is modeling?

We typically build a **conceptual model** of a _subject_ to help us better understand that subject. A good model enables us to reason about its subject, and it will evolve over time as we better understand the subject. There are many varieties of models, including:
* Mental (e.g., the "electron cloud" model of the atom)
* Physical (e.g., a scaled physical model of an atom)
* Electronic (e.g., a web-based atom simulator)

In these examples, the models are not actually atoms, but they help us to comprehend atoms nonetheless. A model's value is in the accuracy and quality of the information we can derive from it. Any inaccuracy, omission, or deviation between the model and its subject is a weakness that impairs the quality and depth of the knowledge we can gain from the model. This is why a model may change so much - as our understanding of the subject improves, we refine our model for higher accuracy in order to derive greater value from it.

## Modeling & Software Development

When we write code, we are modeling our solution for a given problem. This is a special type of model because of its malleability and actionability; it is easy to refine our coded model, and we can derive from it a tool (software) that actually performs the solution as we have coded it. This is what makes development so fun: we can be refine our solution rapidly because code is easy to modify, and we can derive a new version of the tool practically instantly.

### Testing

With such an awesome power at our disposal, we must be aware that having _a solution_ does not mean we have a _good solution_, or even a _correct solution_! There are a number of breakdowns that often occur in the development process:
- **The solution can be wrong:** no matter how good your code is, if it is a broken model of the solution, it won't do what we want
- **The code can be objectively broken:** structural defects in the code can render an otherwise acceptable solution invalid
- **The code can be limited:** it is feasible that we have a "correct" solution, but the model we have built out of code does not result in a tool that suits our needs.

Without testing our solution, we don't know that it solves the problem. Failing to test implies that we're delivering unproven solutions, which is lazy at best, and probably unethical. Yet here we are as an industry, frequently turning out untested, undocumented, and/or broken software! If our goal is to solve problems, we should be able to verify our solutions, right?

As we know from reading Google's article (and from our own professional lives), we _do_ test our software...sort of. There are many approaches to testing our code, some approaches being **much** easier than others. Often, the easiest approaches are chosen - as evidenced in that Google article itself! But if Google is right, _end-to-end tests are too hard to do effectively and sustainably._ Something about that just seems off - how can it be infeasible to perform an entire type of testing well?

### Incomplete Coding

There are two ways of coming at the problem of software testing:
1. Write tests that use your code
2. Write tests that use your software

This dichotomy is the biggest problem with sustainable end-to-end testing -- typically, end-to-end tests work through the software, rather than the code. Unit tests typically work through the code, and Google contends that unit tests are effective and practical! So, what is the difference between these two approaches that makes unit tests practical, and end-to-end tests impractical?

The answer is this: because the unit tests integrate directly with the code itself, they are simply *better*. Tests that directly interface with your code are easier to maintain, because all of the benefits of static analysis that exist with your code now extend to your tests, too. If a test fails, there is a lot of structure that can help you diagnose how, where, and why the failure occurred. 

When your tests do _not_ integrate with your code, they must then know things about your code; typically, this knowledge manifests itself as a DSL in end-to-end tests which describe how to work with the software the code produces.

--------------- TODO below

Contrast this with the common end-to-end testing approach, in which the tests build up their own language to describe how the software works. This is problematic, because this language is not "official" -- only the code itself is an official language. When the code changes, the language in our tests must too; because they are separate entities, it is impossible

Contrast this to a testing strategy that works through the software, cutting out the code, as is common with end-to-end tests. These tests typically use a language that is detached from the language used to write the software. As a result, these tests end up becoming a domain-specific language (DSL) for describing the features and behaviors of the software. This is fine, and totally natural - in fact, this is a good model of how users currently come to understand the software we throw at them. 

But what happens to these tests when the code changes? Since the software is derived from the code, the software has also changed. This implies that our hypothetical DSL must also change to match, if our end-to-end tests are to continue functioning. The lack of a tight coupling

This means that any part of that DSL our tests use may now be invalidated; because that DSL  is not coupled with the language the software itself is built in, there's no easy way to know which parts have actually been invalidated.

## What are Ladon Models?

Ladon establishes an approach to top-down software system design, as opposed to the bottom-up approach that is currently commonplace. Ladon's opinion is that the "top level" of a software's architecture is the description of the features it exposes and the conditions under which those features are available. 

In other words, Ladon models are a means to capture the essence of the software. Let's call this a **feature architecture**, for lack of awareness of a better term. 

As a user might ask, "What does it do and when can it do it?"

### Graphical Representations

If this **feature architecture** is truly the "top level" description of the software system, then it should appear similar in structure to the system itself. All software is a graph - the code we write forms a system of connected things. Look no further than *UML* and *asm* for proof: the former is a language that relies heavily on graphical representations for describing high-level software system architectures, while the latter is low-level machine code that is typically visualized as a graph.

It appears that the **feature architecture** maps nicely into a graphical format: the **nodes** describe the states the software can be in and the **edges** describe the ways the system can transition between those states.

#### Finite State Machines

When software is in a given state, it exposes a certain set of features to whomever or whatever is consuming the software. Further, when the consumer leverages one of the available features, the software may either remain in its current state, or transition into a new state.

Graphs, states, transitions...this should sound familiar: these terms fit the **finite state machine** concept perfectly! In fact, from the perspective of the consumer, the software **is a finite state machine.** [UML appears to have come to this conclusion as well!](https://en.wikipedia.org/wiki/UML_state_machine)

When a Ladon model is "at rest", it is a plain old graph: the model as it exists in code is no more than a graphical representation of the software it models. But we can execute code, so it stands to reason that we should be able to execute these models! In fact, Ladon provides the ability to harness a Ladon model and execute through it. When using this feature, the graph effectively becomes a finite state machine!

This feature of Ladon models is what sets Ladon apart from UML and other system design and modeling tools -- where static diagrams provide no functionality or stability, Ladon-style models can provide both! Ladon models establish not only a language for describing **feature architecture**, but also a structured means by which we can encode actions against that language.

**Note:** *because the distinction between graph and finite state machine is so blurred, Ladon uses the terms node/state and edge/transition are used interchangeably. Sorry about that.*

#### Object Oriented

Ladon is implemented in Ruby, so it takes advantage of Ruby's object-oriented design: states and transitions are described as **classes**. This approach gives Ladon users great flexibility in designing models and classifying various aspects of the feature architecture. For example, you can imagine there exist many varieties of both states (waiting, processing, locked, etc) and transitions (internal, weighted, two-way, etc).

 Only when a graph model is being **executed** is it a finite state machine, and so only in these circumstances is there an actual **instance** of a state. 

---------------------------------------

**Next:** [Ladon Automation Overview](ladon-automations) 