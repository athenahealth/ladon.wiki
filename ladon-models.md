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

Those issues are **the reason** for testing: it is our responsibility to prove that our solution is right, that we have modeled it correctly, and that it fits the needs of the situations it will be used in. Without testing our solution, we don't know that we have solved the problem. In the software industry, failing to test implies that we're giving away or charging money for unproven solutions; the former is indicative of a lack of investment and effort, while the latter is unethical at best.

Yet here we are as an industry, constantly turning out untested, undocumented, and/or broken software! If our goal is to solve problems, we should be able to verify our solutions, right?

As we know from reading Google's article (and from our own professional lives), we _do_ test our software...sort of. There are many approaches to testing our code, some approaches being **much** easier than others. Often, the easiest approaches are chosen - as evidenced in that Google article itself!

On the surface, choosing to emphasize one strategy over another sounds fine; you might think it is their decision how to test, and as long as testing is being done, what is the big deal? The problem is that _difficulty_ is not the only variable across testing strategies! Each different approach to testing has a scope, a goal, and something that the test proves. The last component is the most important: if different testing strategies prove different things, then there is **no relationship** between what constitutes effective testing across multiple paradigms.

To put that in plainer terms: Google is right to argue that you need a mix of unit, integration, and end-to-end tests, but it is wrong to imply that there is some relationship between those categories of tests. As we noted at the top of this section, there are a number of ways that our solution/code/software can be "wrong"; no one testing paradigm will cover all of those possibilities. Unit tests are nice, but they do not prove anything about the solution as an ecosystem.

If Google is right, _end-to-end tests are too hard to do effectively and sustainably._ Something about that just seems off - how can it be impossible to perform an entire class of testing?

### "Lossy Coding"




When we write code, we're specifying an approach to solving a specific problem. As the above list indicates, we can mess up in a number of ways, 

> Our ability to correctly understand and reason about something is directly tied to the quality of the model that we build for it.

Code has structure, flaws, and issues just like the product itself; the health and quality of our code dictates how useful it is for us to reason about the product through the code. The code you write may produce the software you want, but that doesn't mean the code is a high quality model! For example, one major flaw common in code is "lossy coding": every aspect of the product results from its code, despite many of those aspects never being explicitly captured within the code! Often, some components of the product are implicit in our code, something that is derived from other components of the code or the environment in which it will be used.

The problem is that this is a surrendering of knowledge and control: any change to the code can mean a change to one of those implicit parts, even if that's not what we intended! Besides making our development process prone to "accidents", it is also why we have difficulty reasoning about and maintaining software over time: it's too hard to think about our code, because so much of it is hidden. Over time, we can even lose track of what we've put in our code, which is a terrible situation to be in.

### Architecture Modeling

One often-implicit code aspect is **architecture**: all software has it, but we rarely explicitly codify it. Tools such as [UML](https://en.wikipedia.org/wiki/Unified_Modeling_Language) exist to document software architectures, because it turns out that architecture is important. Though better than nothing, these tools have met with limited success and serious concerns about their usefulness. By the time we complete our UML model, it is invalidated by changes to the code.

With this approach, we will always experience this problem. Code is the authoritative source of knowledge regarding the software it produces; *every* part of it is a *fact* of the product, a fundamental aspect that cannot be invalidated. This is in contrast to all things living outside of the code model, such as this UML-style architecture documentation. Such solutions suffer in practice because they are not integrated with the model it documents, and is therefore subject to every form of "out-of-sync" failure imaginable. Anything that knows something about a piece of software without deriving that knowledge from the code reduces to mere conjecture.

This applies to documentation and testing, as well. If we don't codify our feature set architecture, we don't have a "language" to describe those features, so our end-to-end tests can't speak it like unit tests speak the "languages" of our units. How can we expect to write an end-to-end test, if we don't have an end-to-end model?

In short, this is the whole point: "lossy coding" is not only a lazy practice, but also a detrimental one. This is what Ladon modeling is all about: giving us the tools to codify our architectures so they can be leveraged for sustainable, effective reasoning about the software we create.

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