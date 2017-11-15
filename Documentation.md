# Comunica

This document provides an overview of the comunica project.

## Overview

Comunica provides a way to create a program by combining multiple independent building blocks.
These building blocks get linked together based on config files,
as defined by [Components.js](https://www.npmjs.com/package/lsd-components).
The initial goal of Comunica is to provide a modular implementation
of a [Triple Pattern Fragments Client](http://linkeddatafragments.org/software/),
But the core can be used for all kinds of projects.
Additionally, new modules can be added to support more than just the basic TPF implementation.

## Building blocks
The Comunica building blocks are called *Actors*.
These Actors define the format of the input they accept and the corresponding output they produce.
Actors communicate with each other through *Buses*.
A Bus combines all Actors that support the same input and output format,
and allows sending messages to all Actors registered to that Bus.
Meaning that if an Actor requires a certain action to be executed on the data it has,
it goes through the corresponding Bus instead of trying to contact another Actor.
This allows for the building blocks to be more independent.

If an Actor requests a response through a Bus, it usually only requires one single response.
This is where *Mediators* come in.
A Mediator wraps around a Bus and makes sure that every request only gets one response.
How a Mediator does this depends on the implementation.
For example, this could be based on simply choosing the Actor that responds first,
or by taking the Actor with the lowest cost estimate (more on this in the Mediator section).

The interfaces for these main 3 components are defined in the `core` module of Comunica.
All other modules extend the interfaces provided by `core`.

## Components.js
[Components.js](https://www.npmjs.com/package/lsd-components) is a library that allows 
the instantiating and interlinking of software components instead of having to do this in the code itself.
This way the components can be built (and linked) independently.
For a full explanation of how this works we refer to the corresponding
[documentation](http://componentsjs.readthedocs.io/en/latest/).

All config files are written in RDF, specifically JSON-LD,
allowing people more familiar with JSON than RDF to also quickly pick up the framework.

Several config files are required when using Components.js:
 * A config file for every JavaScript class that gets exposed in the module.
 * A config file combining all the exposed classes.
 * A config file defining the instantiations and how they get combined.

Since this is RDF data these files could also be combined into one file
but this is the standard way of working.
Specific examples will be shown in the later sections.

## Triple Pattern Fragments client

# Core components

Here we will describe the 3 core components of Comunica.

TODO: describe general flow here so test function doesn't come as a surprise

## Actor

Actors are the main components that will be executing the required actions.
Most programs will have several Actors executing their actions
and sending their results to each other through the Buses.
The following is a simplified view of the Actor interface.
For a full view we reference the JSDoc documentation (TODO: make that).

```typescript
abstract class Actor<I, T, O> {

  public name: string;
  public bus: Bus<Actor<I, T, O>, I, T, O>;

  constructor(args) {
    // assign parameters and subscribe to bus
  }
  public abstract async test(action: I): Promise<T>;
  public abstract async run(action: I): Promise<O>;
}
```

With I, T and O corresponding to the expected Input, TestResult and Output formats.
As can be seen, every Actor has a name (TODO: what did this correspond to again?),
and a bus it is subscribed to.
The interfaces for T and O are empty, meaning there are no restrictions on the format there.

Besides the constructor, there are 2 functions that every Actor has to inherit: *test* and *run*.

The *test* function is used by Mediators to determine which Actor to call.
As mentioned previously, Mediators have the job of choosing
which Actor will get to execute a given task.
For this they base themselves on metadata provided by the subscribed Actors,
which is provided through the test function.
The Mediator provides the input required with the task to each Actor.
Each of those Actors than needs to respons with `null`
if they are unable to provide results for the given input,
or with a metadata object indicating the costs required to solve that task.
"Costs" is left vague on purpose, allowing different Mediators to focus on different costs,
such as total execution time, # http calls, etc.
It is the responsibility of the Actor to provide decent estimates here.

The *run* function corresponds to actually executing the task this Actor was made for.
Once a Mediator chooses an Actor, this function will be called with the same input as was provided
in the *test* call.

TODO: maybe also include corresponding jsonld here? or make separate components section?

## Bus

A Bus is an aggregation of Actors,
providing several helper functions.
Since the tasks of a Bus are quite simple,
it is usually not needed to extend its functionality
and can be instantiated directly if a new Bus is required.

```typescript
class Bus<A, I, T, O> {

  public name: string;
  protected actors: A[] = [];

  constructor(args) {
    // assign parameters
  }

  public subscribe(actor: A) {
    // subscribe actor
  }

  public unsubscribe(actor: A) {
    // unsubscribe actor
  }

  public publish(action: I): IActorReply<A, I, T, O>[] {
    // test all actors
  }
}

interface IActorReply<A, I, T, O> {
  actor: A;
  reply: Promise<T>;
}
```

The *subscribe*/*unsubscribe* functions are used to add/remove Actors.
The main function for mediators is *publish*,
which requests the test results from all Actors based on the given output.
The result is an array of objects containing the results an corresponding actors.

## Mediator

Mediators have the responsibility of determining which Actors need to be executed
in case multiple options are possible.
First the test metadata gets requested from all Actors,
and based on that the Mediator makes a decision on which Actor to execute.

```typescript
abstract class Mediator<A, I, T, O> {

  public name: string;
  public bus: Bus<A, I, T, O>;

  constructor(args) {
      // assign parameters
  }

  public publish(action: I): IActorReply<A, I, T, O>[] {
    // test all actors
  }

  public async mediateActor(action: I): Promise<A> {
    // test all actors and return the best one
  }

  public async mediate(action: I): Promise<O> {
    // find the best actor and run it
  }

  protected abstract async mediateWith(action: I, testResults: IActorReply<A, I, T, O>[]): Promise<A>;
}
```

When creating a Mediator, only the *mediateWith* function needs to be overloaded.
This function determines what the *best* Actor is, based on the given metadata.
Besides that there are no restrictions on how to actually choose this,
that is completely up to the implementation.

# Linked Data Fragments

# Existing modules/Examples?

## Runner

# Writing a new module

## Extending an existing type

## Creating a new type