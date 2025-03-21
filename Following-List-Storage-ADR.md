# Choosing location of following list storage

## Status

Accepted

## Context

To implement a follower/following system, we must store who each user is following to show their posts.

## Options

### Client Side File Storage

**Pros:**
- could easily adapt currently in development friends list
- less communication between client and server required
- following lists will persist between sessions and servers

**Cons:**
- If multiple users are on the same device they will have the same following 

### Server Side In Memory Database Storage

**Pros:**
- It is likely we will eventually move to this to add greater server control over following
- All data storage is in the same place
- following lists will be per server

**Cons:**
- We will have to communicate following lists with the user each session
- It will take longer to implement

## Decision Outcome

We decided to use client side file storage because it will take less time to implement. We may move to database storage later down the line once more functionality is on the database related to users and posts.