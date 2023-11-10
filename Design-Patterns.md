# Messaging Microservice
## Observer Pattern
The messaging microservice uses the observer design pattern to handle messaging between residents. It allows residents to get quick updates on messages which facilitates easy communication and a simple user experience, while handling all the business logic on the back end of the service.
### Pattern Description
The observer design pattern is used to allow clients to connect to a server, subscribing to a channel, and both push and pull messages and notifications from the server. Multiple clients can connect to a channel, and will receive notifications about new content in the channel.
The reason for using this pattern is it decouples the one-to-many dependency found in many client server architectures, instead allowing for event based handling of notifications. This decoupling allows the clients not to be solely reliant on the server.

The observer pattern uses two objects, the Subject and the Observer. When a subject has any change in state, all observers that are registered to it are notified and can asynchronously update. This is useful for a messaging service as it reduces the amount of polling that needs to happen to receive notifications. Instead, clients observe the channel that is hosted on the server, and when a new message is published, all of the observers receive the notification and can update their channel data.
### Ably
To facilitate the implementation of the observer pattern, the messaging microservice leverages the Ably infrastructure which allows for realtime chat and notifications. Using the Ably websocket connections, channel subscription, message publishing, and client presence are easily accessible to the backend and provide the synchronisation between residents.

Based on the Ably docs (https://ably.com/docs), the observer pattern has been implemented to allow residents to view who is available to chat with, fetch any existing history, and publish messages to each other. In our implementation, each client has a unique id that allows them to connect to a channel, which is the Subject in the pattern nomenclature. This allows for them to publish messages under that id, and any other registered ids get notified of the change in the channel (acting as the Observers in the pattern). 

# Events Microservice
## Promise Pattern

The software design pattern that is used by the events microservice is the promise design pattern. This pattern allows us to use asynchronous programming to manage and handle asynchronous operations with the Events Database.


### Pattern Description

The promise design pattern is a fundamental concept in asynchronous programming that provides an organized and efficient way to manage asynchronous operations during software development. This concept is particularly prevalent in JavaScript and TypeScript, but it is also used by other programming languages and libraries.  Promises help simplify asynchronous code, improve code readability, and enhance error handling. 

There are two key concepts in Promise Patterns which are State Management and Chaining.


#### State Management

Promises have been designed to represent values that are not immediately available to a service or application. They have three primary states: pending, fulfilled, and rejected. These states help with managing the flow of asynchronous operations.



* Pending: When an asynchronous operation has been initiated, its initial state is set as this. Its outcome is unknown at this point.
* Fulfilled: This state represents when the operation has successfully completed and the value is available.
* Rejected: If the operation encounters an error or is unsuccessful, it is set to this state and provides an error reason.


#### Chaining

A special quality about promises is that they are chainable. This allows developers to define a sequence of actions that should occur once the asynchronous operation has been completed. Not only does this help make the code more readable, but it also reduces or removes the need for nested callbacks.


#### Advantages of Promise Design Pattern

There are several different benefits to using the Promise design pattern which also contribute to its popularity and adoption in modern software development.

**Improved Readability**

As mentioned earlier, promises make it really easy to read and maintain code as it provides a structured way of handling successful and unsuccessful asynchronous calls.

**Error Handling**

This pattern provides a standard and consistent way of handling errors which makes it easier to propagate and catch errors during asynchronous operations. Error handling is an integral and critical part of this pattern.

**Predictable Flow**

When writing code with promises, they enforce a predictable flow which allows developers to easily reason and order the execution of code. This predictability is essential for maintaining code quality.


### Pattern Implementation in Events Microservice

In the backend code for the events microservice, the ‘Promise’ design pattern is used extensively with the asynchronous database operations.

The function return types for deleteEvent, getDayEvents, getMonthEvents, getWeekEvents, and modifyEvent are all ‘Promise’. This means that all of these functions return a promise that will eventually be resolved or rejected rather than immediately returning a result. An example can be seen in the following code block.


<table>
  <tr>
  </tr>
</table>



```
export async function addEvent(eventData: AddEventsInterface): Promise<void> {
    try {
        const { data, error } = await supabase
            .from('Events')
            .insert([eventData]);
        if (error) {
            console.error('Error inserting event:', error);
        } else {
            console.log('Event inserted successfully:', data);
        }
    } catch (error: any) {
        console.error('Error:', error);
    }
}
```


Within this code, the ‘await’ keyword is used before ‘supabase’ database operations. This results in the function execution being paused until the Promise resolves or is rejected with an error, in which case the try-catch block catches the error.

In addition, some of the testing code for working with the database uses chaining promises. This can be seen in the following code block, where the async function addSampleEvents first gets called and waits for promise resolution/rejection, then some more testing code gets called.


<table>
  <tr>
   <td><code>// Add async to the function to use await \
addSampleEvents().then(async (): Promise&lt;void> => { \
    // Replace with the actual day for which you want to retrieve events</code>
<p>
<code>    ...</code>
<p>
<code>}</code>
   </td>
  </tr>
  <tr>
   <td>
   </td>
  </tr>
</table>

# Resident Management 
## Design Pattern

Resident Management Design Pattern

Factory Pattern
===============

The resident management microservice uses the factory pattern as our design pattern to allow us to build a consistent and robust user class that we can alter through the use of subclasses. This will allow for a simple implementation of any new user types while maintaining conformity between all user types.

### Pattern Description

The factory pattern is a class-construction based design pattern that allows a developer to easily maintain and update how a class gets constructed without having to redesign the structure of the system. The design pattern promotes robustness and consistency. With the factory method, all applicable class constructors will be called from one factory class which returns an object commonly referred to as a "product". The product can then be used for its intended purpose.

The main objects within the factory design pattern are the creator class, which acts as the factory, the product interface which will output the products for us. With this method, we are able to easily add a new class type to produce by linking it to our creator class. With this, we only need to modify one section of our code instead of structurally refactoring everything. This is useful for our resident management service because it will allow us to add new user types with minimal effort. Since staff is a broad class, we can narrow this down by giving specific roles through this creator class to promote better accessibility and security.

### Use of this design pattern in our microservice

In our microservice we created a user creator that we are using to employ our factory pattern. Currently, we only have a need to create one user type, however, in later versions of our system, we will need to allow multiple user types such as resident, admin, cooks, and nurses to be part of our user class creator. As such, using the factory pattern to maintain a proper class creator will allow us to easily append multiple user types further down the road.

