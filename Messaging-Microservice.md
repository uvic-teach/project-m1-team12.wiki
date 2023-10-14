# Component Diagram
![image](https://github.com/uvic-teach/project-m1-team12/assets/63079400/ddd3bfe2-494f-4fa6-b0b7-7d2ea05d748b)

# Messaging Microservice Textual Interface

## Interface Identity
The messaging interface is the main interface that controls the messaging, announcements, and emergency alert features of the website. This interface includes all endpoints for users subscribing and unsubscribing to channels, sending messages, reviewing history, and checking online presence.

## Resources

There are 5 different resources that are part of the messaging interface:
* publish(channel: string, message: Message): Promise<void>
* subscribe(channel: string, userId:string, onMessage: (message: Message)=> void ): Promise<Subscription>
* unsubscribe(subscription: Subscription): Promise<void>;
*  history(channel: string, limit?: number): Promise<Message[]>
*  presence(channel: string): Promise<PresenceData[]>
The following provides more details about each of the resources in the messaging interface.

### publish
#### Syntax
```
publish(channel: string, message: Message): Promise<void>
```

#### Semantics
The publish operation broadcasts a message to a specific channel
**Parameters:**

* _channel_(String): The name of the channel
* _message_(Message) The message to be sent

**Preconditions:**

* The channel parameter must be an existing channel, and the message must be a valid format

**Postconditions:**

* Returns a Promise with the status of the publish

**Error Handling:**

* 400 Bad Request: If the channel or message parameter are not valid, an error is returned
* subscribe(channel: string, userId:string, onMessage: (message: Message)=> void ): Promise<Subscription>

### subscribe
#### Syntax
```
subscribe(channel: string, onMessage: (message: Message)=> void ): Promise<Subscription>
```

#### Semantics
The subscribe operation subscribes a user to a channel

**Parameters:**

* _channel_(String): The name of the channel
* _onMessage_: (message: Message)=> void) function to handle messages being sent

**Preconditions:**

* The _userId_ is a valid user, the channel exists, and the onMessage function is valid

**Postconditions:**

* Returns a _Subscription_ containing details about the channel and user

**Error Handling:**

* 400 Bad Request: If the channel or message parameter are not valid, an error is returned

### unSubscribe
#### Syntax
```
unSubscribe(subscription: Subscription):  Promise<void>
```

#### Semantics
The unSubscribe operation unsubscribes a user from a channel.

**Parameters:**

* _Subscription_ (Subscription)

**Preconditions:**

* The _subscription_ parameter must be an existing subscription

**Postconditions:**

* Returns a _Promise_ containing the status of the operation

**Error Handling:**

* 404 Not Found: If the _subscription_ parameter doesn’t exist in the database


### history
#### Syntax
```
history(channel: string, limit?: number): Promise<Message[]>
```

#### Semantics
The history operation returns messages broadcast in the channel.

**Parameters:**

* _Channel_(String): channel to retrieve history from
* _Limit_ (Number): max amount of messages to return

**Preconditions:**

* The _channel_ parameter must be a valid channel and limit if included must be a valid number

**Postconditions:**

* Returns message history

**Error Handling:**

* 400 Bad Request: The _channel_ parameter is not a valid channel

### presence
#### Syntax
```
presence(channel: string): Promise<PresenceData[]>
```

#### Semantics
The presence operation detects which users are online in a specific channel

**Parameters:**

* _Channel_ (String): channel in which the presence is being checked

**Preconditions:**

* The _channel_ parameter is an existing channe

**Postconditions:**

* Returns data on who is online

**Error Handling:**

* 400 Bad Request: The _channel_ parameter is not a valid channel