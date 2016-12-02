# Ladon Automation Overview

**Note:** *go read the [Ladon Modeling Overview](ladon-models) if you haven't already.*

This page discusses the Ladon approach to automation.

## What is automation?

Automation is the process of reducing the need for manual involvement in performing an activity. In other words, it is the process of operating something automatically, without requiring human intervention. In context of software, automation is the process of teaching a computer how to do something without a user controlling it. There are many classes of automation upon which we rely in software development, such as automated testing and automated deployment. 

**What does it mean to be an automation?**

We don't automate for the sake of automating; rather, we automate to realize some purpose. In our context, an automation is simply a process by which a computer can manipulate software. In some cases, this involves *working with the software product*, while in others it entails *working with its code.* In every case, this is the definition of the automation's purpose: *"What are we trying to accomplish?"* The process involves planning how to prepare to perform the automation and how to observe the automation.

This is ultimately Ladon's opinion on automation: there are classes of automation, and every automation entails both *working with a subject* (typically a software product or its code) and *observing the consequences of the automation.*

## Ladon Automations

We have two problems to solve: 
1. How to structure behavioral automation
2. How to structure behavioral analysis

The Ladon framework creates an approach to building automations that mirrors that fundamental structure:

- **Object Oriented**: Since automations fit well into classes, Ladon defines `Automation` as a Class
- **Explicitly Configured**: Every `Automation` requires a configuration object for instantiation. This is tracked so we know exactly what external configuration the automation was spawned with.
- **Observable**: We automate to accomplish something, and to know if we've accomplished that something, we must define what that thing and observe it happening. Every Ladon `Automation` instance has a:
  - **Message Logger**: to record and classify text messages capturing knowledge about what happened during execution
  - **Timer**: to record the time that elapses while carrying out any activity within the automation
  - **Data Log**: to record data and data structures that may be relevant for review
- **Continuous Results**: Every `Automation` has a result, at all times -- has it failed in some way, has it accumulated any data during operation? Ladon `Automation` instances can always answer this question with an object representing the current result set.
  - The **result** includes all of the timer, message log, and data log entries

### Phase-based Design

Through the above design, we have a paradigm for creating `Automation`s and handling the empirical observation requirements they involve. This leaves us with the responsibility of capturing the behavior we want to automate.

Ladon believes that all automation consists of discrete **phases** of operation, each phase having a goal it is trying to accomplish. For this reason, Ladon `Automation`s detail their phase plan and implement those phases. When an automation is executed, these phases are triggered in the order explicitly defined within the Automation. This affords us the ability to specify a concrete automation plan that is easy to reason about and follow.

### Two

---------------------------------------

**Next:** [Case Study: Web App Testing](case-study) 