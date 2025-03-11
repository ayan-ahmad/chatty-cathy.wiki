# Client
## Connecting
To connect we need to run (this is done in ClientApplication for us)
```java
stompClient.connectAsync(URL, SessionHandler)
```
Where:
- **URL** is the URL the server is hosted on
- **SessionHandler** is the session handler for the session
## Session Handler
The session handler deals with the connectivity and lifecycle of the WebSocket Session
### afterConnected
This will run after the client is connected to the server
### handleException
This is called whenever there is an error transforming the message into the provided type in `getPayloadType`
### handleFrame
This is called each time we receive a new message from the server
### getPayloadType
This simply returns the payload message type for the handler.
## Subscribing
To listen to the server for messages we subscribe to a topic.

You can do this with:
```java
session.subscribe(TOPIC_ENDPOINT, SessionHandler);
```
Where:
- **TOPIC_ENDPOINT** is a string with the endpoint on the server say `/topic/ping`
- **SessionHandler** is a session handler which `getPayloadType` is of the type of the expected incoming message and has an appropriate `handleFrame`
## Sending
To send messages to the server we can send it with:
```java
session.send(APP_ENDPOINT, OBJECT)
```
Where:
- **APP_ENDPOINT** is the endpoint of the app, keep in mind to keep the assigned prefix (mentioned in [Routing](#Routing))
- **OBJECT** is the object/message you want to send to the server. Ensure this is the correct type expected by the server.
# Server
## Routing
This allows us to know where to send the correct people. (we have these in WebSocketConfig)
### App
This allows us to have an app specific endpoint with the end  `APP_PREFIX` 
```java
config.setApplicationDestinationPrefixes(APP_PREFIX);
```
Where:
- **APP_PREFIX** is the prefix on the endpoint like `/app`
### User
This allows us to deal with user specific endpoints

*This has not been implemented yet, you can check https://www.baeldung.com/spring-websockets-send-message-to-user*

When writing the endpoint you must append `USER_PREFIX` on the client
```java
config.setUserDestinationPrefixes(USER_PREFIX);
```
Where:
- **USER_PREFIX** is the prefix on the endpoint like `/user`
### Topic
*When in Controller you must include*

You can define a prefix for a topic with this
```java
config.enableSimpleBroker(PREFIX);
```
Where:
- **PREFIX** is the prefix for the topic
## Controller
The controller deals with receiving and sending messages.
### Responding

### Receiving
