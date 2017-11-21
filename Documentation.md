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
The main idea behind Comunica is to create a modular [TPF client](http://linkeddatafragments.org/software/).
Many [additions and changes](http://linkeddatafragments.org/publications/) have already been made
based on the original TPF idea.
Combining some of these ideas together and keeping them up to date with the main client implementation
has always been a hassle.
This is where the Comunica client comes in: all modules are written independently,
greatly reducing the dependencies on each other and allowing for easier interoperability.
E.g., an update that provides faster results for triple existence checks can now be used
by adding a module that handles those kinds of patterns,
instead of having to rewrite some of the core functionality.


# Core components

Here we will describe the 3 core components of Comunica.
The internal communication of Comunica works by combining those componens:

1. An Actor requests a response through a Mediator.
2. The Mediator *tests* all Actors in its Bus.
3. Every Actor responds with metadata describing the estimated costs for answering the request.
4. Based on this list of metadata, the Mediator picks the best Actor.
5. That Actor gets to execute the request.
6. The resulting response gets returned to the original request.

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
The Mediator provides the input of the task to each Actor.
Each of those Actors than needs to respond with `null`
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
TODO: maybe wait until this is complete

# Example

Here we will provide an example of a Comunica module,
showing all the components necessary so a module can be used.
We will use a simple HTTP module, which takes an URL and optional metadata as input,
and returns a response stream together with the resulting metadata.

If a module ever wants to do an HTTP call, it can't call our HTTP module directly,
it has to call a Mediator that has a Bus containing one or more HTTP modules.
Since these would all be contained in the same Bus,
it is important that they accept the same input and produce the same kind of output.
To this end, before actually implementing an HTTP module,
we first have to define what an HTTP module would look like,
so all implementations can make use of that interface.

For comunica, the `bus-http` contains the relevant interfaces (and a default HTTP bus),
while `actor-http-node-fetch` contains an implementation, making use of the `node-fetch` library.

## bus-http
Again, some of the code will be simplified.
The following are the TypeScript interfaces found in this module:

### Input interface
```typescript
export interface IActionHttp extends IAction {
  url: string;
  method?: string;
  headers?: string[];
  // ...
}
```
The `IActionHttp` interface defines what the input for HTTP modules should look like,
which, as mentioned before, consists of the URL and some metadata.
All input interfaces should extend the (empty) `IAction` interface.

### Output interface
```typescript
export interface IActorHttpOutput extends IActorOutput, IBody {
  url: string;
  status: number;
  // ...
}

export interface IBody {
  body: NodeJS.ReadableStream;
  // ...
}
```
Similarly, the IActorHttpOutput interface defines what the output should look like.
In this case, it is an extension of both `IActorOutput`,
which is required for all output interfaces,
and the `IBody` interface (which is specific for this case).

### Abstract class
```typescript
export abstract class ActorHttp extends Actor<IActionHttp, IActorTest, IActorHttpOutput> {
  constructor(args: IActorArgs<IActionHttp, IActorTest, IActorHttpOutput>) {
    super(args);
  }
}
```
Those two interfaces defined before allow us to define the abstract `ActorHttp` class.
Note that the more specific generics are used now to extend the `Actor` base class.
The original `IActorTest` is still used though, allowing specific implementations
to decide independently which cost interfaces they can support.
This is the class that defines what all HTTP modules will look like:
if someone writes an HTTP module they should inherit this class
(or write a new abstract class and accept that it will be incompatible with other HTTP modules).

### Bus
A default Bus is defined, making it easier to configure all HTTP interfaces
to subscribe to the same bus.
This Bus can be found in `components/Bus/Http.jsonld`.

```json
{
  "@context": "https://linkedsoftwaredependencies.org/contexts/comunica-bus-http.jsonld",
  "@id": "cbh:Bus/Http",
  "@type": "cc:Bus",
  "comment": "A bus for HTTP request events"
}
```

Note that defining a Bus is quite easy due to its lack of requirements.

### Actor configuration
There is also a config file defining the abstract `ActorHttp` class,
allowing it to be used by the `components.js` library.
```json
{
  "@context": [
    "https://linkedsoftwaredependencies.org/contexts/comunica-bus-http.jsonld",
    "https://linkedsoftwaredependencies.org/contexts/comunica-core.jsonld"
  ],
  "@id": "npmd:@comunica/bus-http",
  "components": [
    {
      "@id": "cbh:Actor/Http",
      "@type": "AbstractClass",
      "extends": "Actor",
      "requireElement": "ActorHttp",
      "comment": "A base actor for handling HTTP events.",
      "parameters": [
        {
          "@id": "cc:Actor/bus",
          "defaultScoped": {
            "defaultScope": "cbh:Actor/Http",
            "defaultScopedValue": { "@id": "cbh:Bus/Http" }
          }
        }
      ],
      "constructorArguments": [
        {
          "@id": "cbh:Actor/Http/constructorArgumentsObject",
          "extends": "cc:Actor/constructorArgumentsObject"
        }
      ]
    }
  ]
}
```

An in-depth description of these configuration files can be found in the components.js documentation.
This file defines what could already be seen in the TypeScript example above,
while the `requireElement` value specifically points to the TypeScript file itself.
Additionally, the HTTP Bus defined above is set as a default value for the bus parameter,
in case no other Bus gets assigned.

## mediatortype-time
TODO: should have defined mediator types already
Remember that an Actor has to return metadata when its *test* function gets called.
In this case, our implementation returns an estimate of how long it will take (in milliseconds).
To this end, we need a Mediator Type that defines *time*.
The `mediatortype-time` library contains a single file defining that type:
```typescript
import {IActorTest} from "@comunica/core";
export interface IMediatorTypeTime extends IActorTest {
  time?: number;
}
```
It's that easy!

## actor-http-node-fetch

The actual implementation of the HTTP actor is quite simple:

```typescript
import {ActorHttp, IActionHttp, IActorHttpOutput} from "@comunica/bus-http";
import {IActorArgs} from "@comunica/core";
import {IMediatorTypeTime} from "@comunica/mediatortype-time";
import fetch from "node-fetch";

export class ActorHttpNodeFetch extends ActorHttp {

  constructor(args: IActorArgs<IActionHttp, IMediatorTypeTime, IActorHttpOutput>) {
    super(args);
  }

  public async test(action: IActionHttp): Promise<IMediatorTypeTime> {
    return { time: Infinity };
  }

  public run(action: IActionHttp): Promise<IActorHttpOutput> {
    return fetch(action.url, action);
  }

}
```

All required functions have been overloaded and the `IMediatorTypeTime` is used as Mediator type.
The *test* function returns the expected type of metadata
(although the estimate is not that accurate...),
while the *run* function returns the result of `node-fetch`,
which itself has an output that matches what is expected.

Besides that the class still has to be defined in the `components.js` format
so it can be integrated with the rest of the system.
But that configuration is also quite standard:

```json
{
  "@context": [
    "https://linkedsoftwaredependencies.org/contexts/comunica-actor-http-node-fetch.jsonld",
    "https://linkedsoftwaredependencies.org/contexts/comunica-bus-http.jsonld"
  ],
  "@id": "npmd:@comunica/actor-http-node-fetch",
  "components": [
    {
      "@id": "chf:Actor/Http/NodeFetch",
      "@type": "Class",
      "extends": "cbh:Actor/Http",
      "requireElement": "ActorHttpNodeFetch",
      "comment": "A node-fetch actor that listens on the 'http' bus.",
      "constructorArguments": [
        {
          "extends": "cbh:Actor/Http/constructorArgumentsObject"
        }
      ]
    }
  ]
}
```

The actual implementation doesn't differ much from the abstract class,
meaning that the interface itself also doesn't differ that much.

## Summary
Writing a new module for Comunica is quite easy if there already is an existing interface:
only the implementation file has to be written, based on the interfaces given by the abstract class.
On the other hand, it is also possible to completely define a new type of module by first creating 
the generic interface for that type of modules.
Additionally, `component.js` config files also have to be written for the implementations.

# Runner

# Complete config example