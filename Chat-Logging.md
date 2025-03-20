# Chat Logging

Chat logging is done by the server. 

Each server has a file called "messages.log" which is stored in `src/main/resources/`.

## Implementation

Chat logging is handled in the `MessageLog` class which is dependency injected into `MessageController` and called each time a message is sent.

If there is an error in accessing `src/main/resources/messages.log`, then an error is logged and the message is not saved to `messages.log`.