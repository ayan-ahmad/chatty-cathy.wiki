# Choosing a Framework to Setup Client and Server

## Status

Proposed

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
#### Cons

### Springboot

#### Pros
#### Cons

## Decision Outcome