# User Stories

These user stories were based on the project brief: [Brief](https://github.com/ayan-ahmad/chatty-cathy/wiki/Brief)

- ## John Doe
    - As a User, I want to be able to have conversations with my friends on line with a link that they sent me, then log off once im done.
    - I also want to be able to identify my friends, and show them who i am.
> #### Applies To:
> - send messages
> - connect to a server at an arbitrary http endpoint
> - view messages from other users next to their user names
> - quit the application
> - choose their user name

- ## Jean Kayak
    - As a popular person, I want my friends messages to stand out so I don't miss them.
    - I also want to be able to block people I don't like, so I'm not wasting my time with them.
> #### Applies To:
> - Friends list where friends are shown differently from others
> - Blocked list where blocked peoples messages don't show
> - User details storage on server (Needed for User lists ^ to be functional)

- ## Bruce Wane
    - As a private and wary person, I want to be able to message people privately, without people seeing what I have to say.
    - I also want to be able to see if a user is liked or not by the community before interacting with them.
    - I also don't want to have to display my name in chat rooms, id prefer to stay anonymous
> #### Applies To:
> - Direct messages
> - User Reputations, (/+rep or /-rep)
> - Command to display user info (/info @[user name])
> - Guests/default user names

- ## Lois Lane
    - As a nosy person, I want to be able to see what people have been talking about before I joined the conversation.
    - I also want to know when I friends come on line, or log off so I always know who's viewing the chats. 
> #### Applies To:
> - Server side chat logs (To view chat history upon connecting)
> - Joining/leaving messages

- ## Wally West
    - as a fast reader, I want to be able to have several different conversations with different people, without needing to constantly disconnect and reconnect to different servers. 

> #### Applies To:
> - Multiple rooms per server (Any user can create/connect to a room)
> - Suggested endpoints (/Exit etc)

# --- After Curve Ball User Stories ---

- ## 001
    - As a user, I want to be able to follow other users and like their posts
> #### Applies To:
> - Follow people to see posts
> - Posts have IDs
> - Ability to like posts
> - Store persistent data in database

- ## 002
    - As a user, I want to be able to log in with a username and password so that my previous preferences can be restored
> #### Applies To:
> - Store persistent data in database
> - Username and password authentication

# Ideas lacking User Stories:
- Styling on your name
- Moderation
- Message of the day