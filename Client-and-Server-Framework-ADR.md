# Choosing a Framework to Setup Client and Server

## Status

Accepted

## Context

At the very core of the project is a client and a server which must be able to connect and communicate with each other. Therefore, a decision needs to be made on which framework to use to implement this core functionality for which the rest of the project will be built on. Different frameworks will offer different features and complexity which must be considered. The chosen framework must be able to achieve our basic project requirements but also provide the ability for us to expand the project with more complex additional requirements. 

## Decision Drivers

Does not come with a large learning curve due to the short timescale of the project

Meets the basic project requirements:

- Ability for a server client connection
- Ability for multiple clients to connect to one server simultaneously
- Ability for clients to send message objects to the server
- Ability for all clients to receive message objects sent by other clients

Have sufficient extendibility for additional requirements to be added later in the project

Is relatively simple to use without relying on large amounts of technical knowledge on sockets, connections and message passing


## Considered Options

### Standard Java with java.net

#### Pros
- Lightweight: no requirements for external frameworks or dependencies. Everything needed is built in with standard Java.
- Control: there is complete control over the communication, threading and data format.
- Simple at small scale: since it just makes use of standard java there is no overhead to learn a new framework/library to create the initial setup.

#### Cons
- Complex at large scale: the simplicity at small scale can become complex as the project grows. Implementing multiple clients, multiple chat rooms, concurrency and error handling adds significant complexity with this framework.
- More boilerplate code: the handling of sockets, input and output streams and threading must be done manually.

### Springboot

#### Pros
- Easier Scalability: Springboot provides additional tools that makes scaling the project with additional functionality much simpler.
- Less boilerplate code: contrary to java.net, Springboot abstracts away from the more low-level networking details reducing the effort and complexity on developers to handle this.

#### Cons
- More overhead: requires a larger runtime footprint when compared with java.net
- Learning curve: there is an additional learning curve to overcome when implementing Springboot as it brings its own annotations, configurations and unique way of running.

## Decision Outcome

The decision was made to move forward with the Springboot implementation. As a team we decided this would be the best way forward and that it is the better fit for our project and its requirements. The biggest factor in this was the ability to scale. While java.net may initially be the simpler option our project will go beyond just basic message passing. Due to these further requirements Springboot will be significantly easier to scale and include our additional features. Additionally, in order to implement features with java.net we would have to write more code to handle a lot of the low-level networking details manually. This is not only more complicated but would slow down development leading to less features being delivered. Making use of Spingboot's abstraction will make our development process much easier. Additionally, most of our team has prior experience with Springboot which means that the initial learning curve will be much easier to overcome without too much difficulty. The final point to note is that due to the small footprint of our project we are not concerned about the slightly larger runtime footprint of Springboot, this will not be noticeable with our project.