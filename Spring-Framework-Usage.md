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
Defines how messages are routed to the appropriate destinations (configured in `WebSocketConfig`).

### Application Prefix
Defines global endpoints:

```java
config.setApplicationDestinationPrefixes(APP_PREFIX);
```

Where:
- **APP_PREFIX**: The prefix for application endpoints (e.g., `/app`).

Client-Side Usage:
- When sending messages, prefix the destination with `/app`, e.g., `/app/chat`.

### User Prefix
Used for user-specific message routing (*Not yet implemented*). For details/implementation, refer to [Baeldung](https://www.baeldung.com/spring-websockets-send-message-to-user).

Configure the prefix:

```java
config.setUserDestinationPrefixes(USER_PREFIX);
```

Where:
- **USER_PREFIX**: The prefix for user destinations (e.g., `/user`).

Client-Side Usage:
- When subscribing to user-specific queues, prefix the destination with `/user`, e.g., `/user/queue/notifications`.

### Topic Prefix
Defines prefixes for topics:

```java
config.enableSimpleBroker(PREFIX);
```

Where:
- **PREFIX**: The topic prefix (e.g., `/topic`).

Client-Side Usage:
- When subscribing to topics, prefix the destination with `/topic`, e.g., `/topic/updates`.

# Controller
The controller handles incoming and outgoing messages.

## Receiving Messages
Define a method to receive messages:

```java
@MessageMapping("/chat")
@SendTo("/topic/messages")
public Message handleMessage(Message message) {
    return message;
}
```

Where:
- `@MessageMapping("/chat")`: Listens for messages sent to `/app/chat` (client must prefix with `/app`).
- `@SendTo("/topic/messages")`: Broadcasts the response to all subscribers of `/topic/messages`.

## Responding to a User
To send a response to a specific user:

```java
@Autowired
private SimpMessagingTemplate simpMessagingTemplate; // This does not yet exist in our controller so you must add

...

@MessageMapping("/private-message")
public void privateMessage(@Payload Message message, Principal user) {
    messagingTemplate.convertAndSendToUser(user.getName(), "/queue/reply", message);
}
```

Where:
- The server listens to client calls to `app/private-messsage`
- The client subscribes to `/user/queue/reply` to receive messages directed to them (remember to add to `enableSimpleBroker`)
