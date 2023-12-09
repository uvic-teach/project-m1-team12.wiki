# Software Architecture Document

st of residents, a list of staff (who have messaging turned on), and a search bar. From here, residents can find who they want to chat with and click their name. This will then bring up a text-like interface, allowing text-only messaging. Staff will also be included in this chat feature, however they will be able to choose whether or not they are visible to residents in the chat interface.

Alerts: The app will also have an alert feature in the form of a big red button on the home page of the app. Clicking this will push a notification to the administration and to any nurses assigned to the resident.

Registration: For the application sign up, only the administration will be able to create, modify or delete accounts. There will be no public facing registration form. All accounts must be created through the admin panel, including staff accounts. From there the admin can set roles such as nurse/kitchen/resident, assign staff to residents, change names and passwords, etc. For other users to join the app, they will be given a username and password from the admin team to login. The idea is for the front desk of the home to have admin, and for residents to be able to come to the front desk for help when they need it. Nurses will also be able to view residents medical information through the resident portal.


### Purpose and Scope of the SAD

This Software Architecture focuses on content for Maintainers of the system, with the purpose of onboarding new developers. Its scope is limited to the three microservices, and the component & connector, module, and allocation views for each of those services.


## Architecture Background


### Problem Background

To fulfil the requirements of the EasyLife project, there was one main constraint that was considered, which was its structure. Given the requirements of the modules in the system, a microservice architecture was selected as it was deemed the most fitting to our desired functionality. The messaging, user management, and events features of the project have very little coupling, meaning they have been separated to avoid unnecessary code entanglement, and use no shared resources.


### System Overview

The general purpose and function of this system is to act as a tool for residents and staff to use in a residential home. There will be 3 components to this tool: Resident Messaging, Resident Management, and an Event Planner. Overall, the system will help users within the residential home seamlessly sign up for activities, communicate with other users, and manage their information.

**Resident Messaging:**

The goal of the Resident Messaging microservice is to allow the system's users, primarily the residents, the ability to communicate with other system users. This microservice boasts the ability to have multiple conversations at one time, as well as an emergency alert and an administrator broadcast in case they need to inform users of any immediate dangers or threats.

**Resident Management:**

The Resident Management microservice is the hub for all user information. This subsystem will allow admin users to create and delete users as people come and go from the residential home. Furthermore, this microservice will act as the authentication process for our system and users will be able to log in to allow them to use our other subsystems with their personal information and log out when they are done.

**Events:**

The Events microservice is used to manage all of the calendar event-related data in the system. It includes adding, modifying, and removing calendar events that are available for the residents. Administrators and chefs can also add meal events that indicate the mail options available for the residents. 


### Context

The goal easylife has for the software architecture is to create a maintainable system that is well documented with reasoning behind our choices. Software Architecture is crucial to ensure that all the company's goals and user expectations are met. If the architecture is completed correctly the system should be maintainable, and scalable. Software architecture, like system engineering, focuses on design building and maintaining systems, so having a well documented architecture will be beneficial for team members to understand the system and how components work together. 


### Driving Requirements

**Functional Attributes**

Each microservice has several different functional attributes that define the capabilities and requirements of the system.

_Resident Management Microservice_



* Adding users to the system
* Deleting users from the system
* Allowing users to login/logout of system

_Resident Messaging Microservice_



* Sending a message to another user in the system
* Receiving messages from other users in the system
* Broadcasting announcements to users

_Events Microservice_



* Adding calendar and meal events
* Deleting calendar and meal events
* Viewing calendar and meal events in the upcoming day, week, and month

**Quality attributes**

_Resident Management Microservice_

_Performance: _The resident and admin management interface will not use most of its components too frequently, however the get methods will likely be used the most out of all other interfaces. Due to this, the get methods will be designed to prioritise speed first while the add and delete methods will prioritise precision.

_Reliability: _It is essential that the resident management service is reliable because it is a service that allows all other services to be used. It must be accessible at all times and it must never provide false information or throw unhandled errors. Error Handling will be a priority since the integrity of this micro service is so important.

_Resident Messaging Microservice_

Performance: The messaging interface aims to provide unnoticeably small delivery times for sending and receiving a message, and minimal wait time when loading and starting conversations. Publishing a message and checking online presence should complete within 0.1 seconds, Subscribing and Unsubscribing should be completed within 1 second, and history for conversations should take at most 5 seconds to complete, with shorter times expected for smaller conversations.

Availability: Users should always be able to rely on the emergency alert feature to send an alert, so the messaging microservice aims for a 99.99% uptime. This is supported by Ably’s commitment to 99.999% uptime and vercel’s commitment to 99.99% uptime.

_Events Microservice_

Performance: The CalendarEvents interface aims to provide fast response times to retrieve, remove, and modify events. In order to have a fast response time, getMonthEvents, getWeekEvents, and getDayEvents return an Event[] within 1 second. Operations that involve modifications to the Events Database like the addEvent, deleteEvent, and modifyEvent should complete within 3 seconds.

Availability: Users should have consistent access to the CalendarEvents; therefore, the CalendarEvents should maintain 99% uptime.

**Rationale and design issues**

_Resident Management Microservice_

The design of the Resident Management interface is guided by common practices and industry standards to make it easy for developers to understand and use. We will follow these practices when creating our Resident and Admin interfaces to make their use easily understandable and straightforward. This promotes consistency and avoids ambiguity within our interface to make sure the process does not hinder the user's experience.

We have also designed our system with modularity in mind. This is to improve the maintainability of our system and to allow for easy expansion down the line. With this design style kept in mind, we will be able to keep our interface reliable while trying to improve on the performance over time.

_Resident Messaging Microservice_

The messaging interface follows a standard subscription-publisher data flow, which was chosen due to its versatile use cases. 1:1 messaging, emergency alerts, and application wide announcements can all be implemented using the subscription model which allows for reuse of code. The data types were defined with anything not absolutely necessary as optional to allow for a simple integration experience.

The interface was also defined in a simple and modular way, with many different features being implemented using only 5 core functions: publish, subscribe, unsubscribe, presence, and history. This allows for a much simpler onboarding process for new developers, and allows for good maintainability.

_Events Microservice_

The design of the Events interface is guided by common practices and industry standards to make it easy for developers to understand and use. There was also a decision to use a standardised DateTimeFormat for the date and time parameters of an event. This promotes consistency and avoids ambiguity with any date and time representations.

The interface has also been designed for modularity and maintainability. Each event related operation has been split into a different resource: getMonthEvents, getWeekEvents, getDayEvents, addEvent, deleteEvent, and modifyEvent. This also allows for the interface to easily have functionality added to it if needed.


### Analysis Results

To analyse our system we used question sets to get responses from another team and critically examine the results of our questions to what we have done. This allows us to see potential opportunities for improvement, and reflect on what we did well. The 3 microservice used in the Easylife system each created a question set that allowed them to analyse their system and see how improvements can be made.

_Resident Messaging Analysis_

To ensure that the structure and architectural decisions of the messaging microservice are fit for maintenance for a new developer, we conducted a review along with the following questions:

1. What tactic would you use for recovering from a fault? 

2. Does the level of detail of the Resident Messaging Activity Diagram provide enough clarity on its operation?

3. What strategies have been put in place to ensure availability in the event of a failed deployment?

Based on the results of this architecture review, it was concluded that in addition to the recovery availability tactic already used by the Messaging Microservice, a detection tactic such as ping/echo or heartbeat could be used to help determine if the service goes down. The current architecture allows for a clear path to recovering from issues, but we had not taken into account detection of an issue in the first place. By adding this new availability tactic, we can ensure the uptime of the service.

It was also determined during the review that for onboarding new developers in a Maintainer role, the activity diagrams could be expanded to include more loops and branches for responses from a resident during the messaging process. These diagrams were created specifically to show the initialization of a message thread, so the omission of the other paths is not an error with the original document. However, adding these other data flows would be helpful to illustrate the alternatives and make the entire view more robust, especially when explaining the use case to new developers.

Finally, strategies for dealing with failed deployment were discussed and dockerization was suggested to facilitate the ability to rollback changes if there was an issue deploying an update. Currently we have no tactics in place specifically for issues deploying updates, and no other tactic beyond the retry mechanism for recovery. By implementing a form of containerization, we could achieve a wider range of availability options across multiple scenarios, including at deployment time and at runtime.

Overall the review was a useful tool in reflecting on the structure and tactics of the microservice, and it was concluded that the current documentation and plans were sound, and could be expanded upon with further sprints and iteration cycles.

_Resident Management Analysis_

Our team conducted a review of our architecture using 3 critical questions that would give us insight into other paths to improve our microservice. We asked the following 3 broad questions to analyse and potentially implement the strategies stated: 



1.  To keep critical systems available, what tactics would you use?
2. What are good strategies to use to ensure all users of a system behave differently when the state of a user changes?
3. What tools and methods would you use to easily upgrade your system in the event of a change such as new features or components?

After conducting an architecture review of the Resident management microservice using the three questions we concluded that we could use multiple different strategies to improve our availability, state management, and system upgrades. 

In the resident management microservice, we currently use exception handling to ensure that users are constantly able to stay active on our system. During our review, we found that other teams recommend using a load balancer to see which services are alive, and which ones can be targeted. They use the load balancer to make sure no new request gets sent until the load decreases. In future iterations of our project, we could use a load balancer along with exception handling to ensure the availability of our service is high. This would change a lot of our current configurations, however it could improve the availability of our system if implemented.

When managing state change, we currently check what type of user is using our system and react accordingly using different instances. The idea that the other team had was similar to our current method in which they use a manager class to support entities of similar types. This strategy combined with ours would not be too challenging to complete as they are very similar Ideas, and using them will help our microservice manage state in an efficient way.

We are currently using manual deployments to deploy our code when a new version is ready for release. This process is timely and requires all of us to approve the new changes and test each microservice individually. This allows us to make sure everything is in working order before we deploy, however it is a timely process. Having integration and unit tests built into our version control system, as well as setting up an automatic deployment pipeline like the other team suggested would be very useful for us to implement as it would make our system more resilient to changes, and creates faster upgrades.

_Events Analysis_

The architecture review conducted with another team led to key insights on aspects of the microservice that could have been improved. There were three questions asked to the other team for the analysis: \




1. What strategies and technologies are implemented in your system, to ensure scalability and maintain performance during peak loads?
2. What mechanisms are in place to ensure data consistency and integrity, especially when entities/objects are created, modified, and/or removed?
3. What are the key interfaces used to ensure seamless cohesion with other microservices?

Through these questions, we learned that in order to create a scalable and maintainable system during peak loads, the other team is using docker containers to host each of the microservices. This makes it possible to manage times of high loads, as containers can be built and run to manage increased traffic. Another technology that has been implemented as part of the other system that helps with performance is hosting the microservice on Cloudflare. Cloudflare dynamically caches sites for regions with high traffic which reduces the loads on servers. The Events Microservice ensures scalable and maintainable performance during peak loads by using asynchronous database calls. The microservice is hosted on fly.io and uses a Supabase database. In hindsight, it could be really valuable to set up docker containers for the microservice, as not only would it provide better performance, but the containers would make development on different machines with different people very efficient. Furthermore, we did not know that Cloudflare could dynamically cache sites where there is high traffic. Deploying the Events Microservice on Cloudflare could significantly help with these peak loads.

The other team had a different approach to managing data consistency and integrity. They had a singleton queue with mutexes to ensure that multiple reads and writes do not occur at the same time to the same data entity. This resulted in them having a higher consistency and integrity of data as it decreased the probability of race conditions. Currently, in the Events Microservice, events can only be added or removed by the administrator. Currently, the only administrator in charge of adding events are the developers of the events Microservice. However, in the future, when there are multiple administrators creating and removing events, it could be very valuable to include mutexes in the code to avoid race conditions.

The key interfaces that the other team uses to interact with other microservices are the User structure, and standardised RESTful interfaces. The user structure contains the user information such as name, birthdate, and more. This structure is copied across all other microservices. Besides that, they use standardised RESTful interfaces to query microservices, just as we do with all of our microservices. Basic HTTP, POST,GET,DELETE, and other requests are used to to maximise compatibility across all microservices, no matter the design or language.


### Mapping Requirements to Architecture

In Milestone 2, each team used a different design pattern to successfully implement one or more of the functional requirements that pertain to each microservice.

**Resident Messaging Microservice - Observer Pattern**

The messaging microservice uses the observer design pattern to handle messaging between residents. It allows residents to get quick updates on messages which facilitates easy communication and a simple user experience, while handling all the business logic on the back end of the service.

_Pattern Description_

The observer design pattern is used to allow clients to connect to a server, subscribing to a channel, and both push and pull messages and notifications from the server. Multiple clients can connect to a channel, and will receive notifications about new content in the channel. The reason for using this pattern is it decouples the one-to-many dependency found in many client server architectures, instead allowing for event based handling of notifications. This decoupling allows the clients not to be solely reliant on the server.

The observer pattern uses two objects, the Subject and the Observer. When a subject has any change in state, all observers that are registered to it are notified and can asynchronously update. This is useful for a messaging service as it reduces the amount of polling that needs to happen to receive notifications. Instead, clients observe the channel that is hosted on the server, and when a new message is published, all of the observers receive the notification and can update their channel data.

_Ably_

To facilitate the implementation of the observer pattern, the messaging microservice leverages the Ably infrastructure which allows for realtime chat and notifications. Using the Ably websocket connections, channel subscription, message publishing, and client presence are easily accessible to the backend and provide the synchronisation between residents.

Based on the Ably docs (https://ably.com/docs), the observer pattern has been implemented to allow residents to view who is available to chat with, fetch any existing history, and publish messages to each other. In our implementation, each client has a unique id that allows them to connect to a channel, which is the Subject in the pattern nomenclature. This allows for them to publish messages under that id, and any other registered ids get notified of the change in the channel (acting as the Observers in the pattern).

**Resident Management Microservice - Factory Pattern**

The resident management microservice uses the factory pattern as our design pattern to allow us to build a consistent and robust user class that we can alter through the use of subclasses. This will allow for a simple implementation of any new user types while maintaining conformity between all user types.

_Pattern Description_

The factory pattern is a class-construction based design pattern that allows a developer to easily maintain and update how a class gets constructed without having to redesign the structure of the system. The design pattern promotes robustness and consistency. With the factory method, all applicable class constructors will be called from one factory class which returns an object commonly referred to as a "product". The product can then be used for its intended purpose.

The main objects within the factory design pattern are the creator class, which acts as the factory, the product interface which will output the products for us. With this method, we are able to easily add a new class type to produce by linking it to our creator class. With this, we only need to modify one section of our code instead of structurally refactoring everything. This is useful for our resident management service because it will allow us to add new user types with minimal effort. Since staff is a broad class, we can narrow this down by giving specific roles through this creator class to promote better accessibility and security.

Use of this design pattern in our microservice

In our microservice we created a user creator that we are using to employ our factory pattern. Currently, we only have a need to create one user type, however, in later versions of our system, we will need to allow multiple user types such as resident, admin, cooks, and nurses to be part of our user class creator. As such, using the factory pattern to maintain a proper class creator will allow us to easily append multiple user types further down the road.

**Events Microservice - Promise Pattern**

The software design pattern that is used by the events microservice is the promise design pattern. This pattern allows us to use asynchronous programming to manage and handle asynchronous operations with the Events Database.

_Pattern Description_

The promise design pattern is a fundamental concept in asynchronous programming that provides an organised and efficient way to manage asynchronous operations during software development. This concept is particularly prevalent in JavaScript and TypeScript, but it is also used by other programming languages and libraries. Promises help simplify asynchronous code, improve code readability, and enhance error handling.

There are two key concepts in Promise Patterns which are State Management and Chaining.

_State Management_

Promises have been designed to represent values that are not immediately available to a service or application. They have three primary states: pending, fulfilled, and rejected. These states help with managing the flow of asynchronous operations.

Pending: When an asynchronous operation has been initiated, its initial state is set as this. Its outcome is unknown at this point.

Fulfilled: This state represents when the operation has successfully completed and the value is available.

Rejected: If the operation encounters an error or is unsuccessful, it is set to this state and provides an error reason.

_Chaining_

A special quality about promises is that they are chainable. This allows developers to define a sequence of actions that should occur once the asynchronous operation has been completed. Not only does this help make the code more readable, but it also reduces or removes the need for nested callbacks.

_Advantages of Promise Design Pattern_

There are several different benefits to using the Promise design pattern which also contribute to its popularity and adoption in modern software development.

Improved Readability: As mentioned earlier, promises make it really easy to read and maintain code as it provides a structured way of handling successful and unsuccessful asynchronous calls.

Error Handling: This pattern provides a standard and consistent way of handling errors which makes it easier to propagate and catch errors during asynchronous operations. Error handling is an integral and critical part of this pattern.

Predictable Flow: When writing code with promises, they enforce a predictable flow which allows developers to easily reason and order the execution of code. This predictability is essential for maintaining code quality.

_Pattern Implementation in Events Microservice_

In the backend code for the events microservice, the ‘Promise’ design pattern is used extensively with the asynchronous database operations.

The function return types for deleteEvent, getDayEvents, getMonthEvents, getWeekEvents, and modifyEvent are all ‘Promise’. This means that all of these functions return a promise that will eventually be resolved or rejected rather than immediately returning a result. An example can be seen in the following code block.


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


```
// Add async to the function to use await \
addSampleEvents().then(async (): Promise<void> => { \
    // Replace with the actual day for which you want to retrieve events
    ...

}
```



## Views


#### Use Case View

Resident Messaging Use Case


<table>
  <tr>
   <td>Use Case
   </td>
   <td>1. Resident_Messaging
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td> Resident wants to message another resident
   </td>
  </tr>
  <tr>
   <td>Actors
   </td>
   <td>Resident
   </td>
  </tr>
  <tr>
   <td>Assumptions
   </td>
   <td>Resident knows the first and last name of the Resident they want to message 
   </td>
  </tr>
  <tr>
   <td>Steps
   </td>
   <td>
<ol>

<li>Logs into system

<li>Select the messaging icon

<li>Select resident to message

<li>Type out a message

<li>Send the message
</li>
</ol>
   </td>
  </tr>
  <tr>
   <td>Variations
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Non-functional
   </td>
   <td>Performance Mean: A message sent to another resident, should be sent to the other resident within 1 second
   </td>
  </tr>
  <tr>
   <td>Issues
   </td>
   <td>Should there be other mediums of messages a resident can send to another resident? (ie. images, audio, video, etc.)
   </td>
  </tr>
</table>


Resident Check events and check schedule use case


<table>
  <tr>
   <td>Use Case
   </td>
   <td>2. Resident_Check_Event_Schedule
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>Resident wants to check upcoming events for a specific time period
   </td>
  </tr>
  <tr>
   <td>Actors
   </td>
   <td>Resident
   </td>
  </tr>
  <tr>
   <td>Assumptions
   </td>
   <td>Resident knows the time period they want to check upcoming events for 
   </td>
  </tr>
  <tr>
   <td>Steps
   </td>
   <td>
<ol>

<li>Resident logs into system

<li>Resident selects Event Calendar

<li>Resident selects time period (day, week, month) to check events for
</li>
</ol>
   </td>
  </tr>
  <tr>
   <td>Variations
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Non-functional
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Issues
   </td>
   <td>How can we create a simple and intuitive interface to allow seniors to effectively navigate the upcoming events for a certain time period?
   </td>
  </tr>
</table>


Check medical information use case


<table>
  <tr>
   <td>Use Case
   </td>
   <td>3. Check_Medical_Information
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>Nurse wants to check Resident's medical information 
   </td>
  </tr>
  <tr>
   <td>Actors
   </td>
   <td>Nurse
   </td>
  </tr>
  <tr>
   <td>Assumptions
   </td>
   <td>The nurse has an account with the correct privileges.
<p>
Residents data exists in the system.
   </td>
  </tr>
  <tr>
   <td>Steps
   </td>
   <td>
<ol>

<li>Nurse logs in to their account

<li>Nurse searches for resident

<li>Nurse selects who's medical information they wish to check

<li>Nurse selects dropdown for relevant medical information

<li>Nurse reads relevant medical information
</li>
</ol>
   </td>
  </tr>
  <tr>
   <td>Variations
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Non-functional
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Issues
   </td>
   <td>How can we make a simple resident search system to make finding information hassle-free
   </td>
  </tr>
</table>


Select dinner option use case


<table>
  <tr>
   <td>Use Case
   </td>
   <td>4. Select_Dinner_Option
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>Resident wants to see what the dinner options are and selects the meal they want.
   </td>
  </tr>
  <tr>
   <td>Actors
   </td>
   <td>Resident
   </td>
  </tr>
  <tr>
   <td>Assumptions
   </td>
   <td>The cook has already added the daily meal plan
   </td>
  </tr>
  <tr>
   <td>Steps
   </td>
   <td>
<ol>

<li>Resident turns on device

<li>Resident clicks daily meal plan

<li>Resident clicks dinner 
<ol>
 
<li>Three options pop up on screen
</li> 
</ol>

<li>Resident clicks the dinner they are interested in 
<ol>
 
<li>A short description of the meal pops
 
<li>Allergy warnings pop up
</li> 
</ol>

<li>Resident goes back to the other meals

<li>Resident picks another meal

<li>Resident selects the “I want this” button

<li>Resident picks a time

<li>Resident clicks done
</li>
</ol>
   </td>
  </tr>
  <tr>
   <td>Variations
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Non-functional
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Issues
   </td>
   <td>How can we make a simple but intuitive back button for the residents to see if they don’t want a specific meal.
   </td>
  </tr>
</table>


Add meals use case


<table>
  <tr>
   <td>Use Case
   </td>
   <td>5. Add_Meals
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>Cook wants to add daily meal options
   </td>
  </tr>
  <tr>
   <td>Actors
   </td>
   <td>Cook
   </td>
  </tr>
  <tr>
   <td>Assumptions
   </td>
   <td>Cook knows what meals are being offered and has correct permissions
   </td>
  </tr>
  <tr>
   <td>Steps
   </td>
   <td>
<ol>

<li>Cook logs into system

<li>Cook chooses Menu option on home screen

<li>REPEAT 
<ol>
 
<li>Cook selects day they want to update
 
<li>Cook selects which meal of the day to update
 
<li>Cook adds up to 3 different options for that meal
    UNTIL Cook has imputed all menu options.
<ol>

<li>Cook saves menu

<li>Cook logs out of system
</li>
</ol>
</li>
</ol>
</li>
</ol>
   </td>
  </tr>
  <tr>
   <td>Variations
   </td>
   <td><strong>#3c</strong>: cook adds menu options <strong>or</strong> cook updates existing options <strong>or</strong> cook deletes an existing option
   </td>
  </tr>
  <tr>
   <td>Non-functional
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Issues
   </td>
   <td>How do residents get notified when a menu option is updated? When is the deadline to finalize meal options before the meal is served?
   </td>
  </tr>
</table>


Update Schedule use case 


<table>
  <tr>
   <td>Use Case
   </td>
   <td>6. Update_Schedule
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>Admin wants to update schedule
   </td>
  </tr>
  <tr>
   <td>Actors
   </td>
   <td>Admin 
   </td>
  </tr>
  <tr>
   <td>Assumptions
   </td>
   <td>Admin has the correct and updated schedule for the upcoming events
   </td>
  </tr>
  <tr>
   <td>Steps
   </td>
   <td>
<ol>

<li>Admin logs on to system

<li>Admin selects calendar button on home screen

<li>Admin Chooses to add events to calendar

<li>REPEAT: 
<ol>
 
<li>Admin Selects which day they want to update
 
<li>Admin add events to that calendar day
    UNTIL admin has no more days they  need to update 
<ol>

<li>Admin Saves the Changes

<li>Admin Logs out of the system
</li>
</ol>
</li>
</ol>
</li>
</ol>
   </td>
  </tr>
  <tr>
   <td>Variations
   </td>
   <td><strong>#4b</strong>: Admin can add event <strong>or</strong> Admin can update an existing event <strong>or</strong> Admin deletes existing event
   </td>
  </tr>
  <tr>
   <td>Non-functional
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Issues
   </td>
   <td>How do the residents get notified of an event being changed? How late can an event get updated before it is scheduled to occur?
   </td>
  </tr>
</table>


Add and remove residents use case


<table>
  <tr>
   <td>Use Case
   </td>
   <td>7. Administrator_Add/Remove_Resident
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>The administrator wants to add a resident to the system
   </td>
  </tr>
  <tr>
   <td>Actors
   </td>
   <td>Admin
   </td>
  </tr>
  <tr>
   <td>Assumptions
   </td>
   <td>Admin knows information for the resident they want to add to the system (or which resident they want to remove)
   </td>
  </tr>
  <tr>
   <td>Steps
   </td>
   <td>
<ol>

<li>Admin logs on to system

<li>Admin selects User Admin button on home screen

<li>Admin clicks the manage resident button

<li>Admin clicks the Add Resident Button

<li>Admin adds a new resident

<li>Admin presses “confirm” button

<li>Admin saves the changes

<li>Admin logs out of the system
</li>
</ol>
   </td>
  </tr>
  <tr>
   <td>Variations
   </td>
   <td><strong>#4 and #5</strong>: Admin can add a resident <strong>or</strong> Admin can remove a resident
   </td>
  </tr>
  <tr>
   <td>Non-functional
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Issues
   </td>
   <td>What information should an admin have to enter to register a resident?
   </td>
  </tr>
</table>


Administrator announcements use case


<table>
  <tr>
   <td>Use Case
   </td>
   <td>8. Administrator_Announcement
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>Administrator wants to send an announcement/notification to all residents
   </td>
  </tr>
  <tr>
   <td>Actors
   </td>
   <td>Admin, Resident
   </td>
  </tr>
  <tr>
   <td>Assumptions
   </td>
   <td>Admin has an announcement to broadcast and the system is on
   </td>
  </tr>
  <tr>
   <td>Steps
   </td>
   <td>
<ol>

<li>Admin logs into the system

<li>Admin selects the Send Announcement Button

<li>Admin inputs the announcement text

<li>Admin selects Send

<li>Admin confirms they want to send

<li>System sends the announcement to all residents
</li>
</ol>
   </td>
  </tr>
  <tr>
   <td>Variations
   </td>
   <td>4. Admin selects Cancel
   </td>
  </tr>
  <tr>
   <td>Non-functional
   </td>
   <td>None
   </td>
  </tr>
  <tr>
   <td>Issues
   </td>
   <td>Should the admin be able to target specific users?
   </td>
  </tr>
</table>




<p id="gdcalert1" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image1.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert2">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image1.png "image_tooltip")



#### Module View


##### EasyLife Component Diagram



<p id="gdcalert2" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image2.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert3">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image2.png "image_tooltip")



##### Messaging Microservice Component Diagram



<p id="gdcalert3" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image3.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert4">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image3.png "image_tooltip")



##### Events Microservice Component Diagram



<p id="gdcalert4" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image4.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert5">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image4.png "image_tooltip")



##### Resident Management Microservice Component Diagram



<p id="gdcalert5" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image5.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert6">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image5.png "image_tooltip")



#### Component and Connector View


##### Messaging Microservice Activity Diagram



<p id="gdcalert6" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image6.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert7">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image6.png "image_tooltip")



##### Events Microservice Activity Diagram



<p id="gdcalert7" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image7.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert8">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image7.png "image_tooltip")



##### Resident Management Activity Diagram



<p id="gdcalert8" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image8.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert9">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image8.png "image_tooltip")



##### Messaging Microservice State Diagram



<p id="gdcalert9" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image9.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert10">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image9.png "image_tooltip")



##### Events Microservice State Diagram



<p id="gdcalert10" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image10.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert11">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image10.png "image_tooltip")



##### Resident Management State Diagram


#### 

<p id="gdcalert11" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image11.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert12">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image11.png "image_tooltip")



#### Allocation View


##### Messaging Microservice Deployment Diagram



<p id="gdcalert12" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image12.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert13">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image12.png "image_tooltip")



##### Events Microservice Deployment Diagram



<p id="gdcalert13" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image13.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert14">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image13.png "image_tooltip")



##### Resident Management Deployment Diagram



<p id="gdcalert14" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image14.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert15">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image14.png "image_tooltip")



## Mapping Between Views

In order to gain a better understanding of how our system works, use case, component and connector, allocation, and module views were used to illustrate how different elements of our system work in conjunction. These views can be mapped to each other as follows:



* Use Case View and Component and Connector View
* Allocation and Module View
* Component and Connector View and Module View


### Mapping Between Use Case View and Component and Connector View

The use case view embodies the requirements and flow that each of the services need to provide. The component and connector view diagrams provide the runtime basis for these requirements, showing the links between actors and participants, as well as how the flow of data and control move between them. By using activity and state diagrams, each use case has been decomposed and expanded upon to reflect the reality of the runtime needs for each scenario.


### Mapping Between Allocation and Module View

The allocation view deployment diagrams show the relationship between nodes and artifacts deployed on those nodes. The module view connector diagrams show how the interfaces between these nodes, and how they should be accessed. For example, the Resident Management microservice relies on the Resident database in the deployment diagram, and in the connector diagram the add, get, and delete functions are detailed, which interface with the database. This mapping allows for a more granular view of how the system architecture works.


### Mapping Between Component and Connector View and Module View

The module view component diagrams show how each interface and components connect together. The component and connector view state diagrams show how each interface created in the component diagram will change the state of the microservice. For example, the messaging microservice declares several functions in their interface in the component diagram such as subscribe and publish. Those methods are mapped in the component and connector state diagram and it shows how the system's state changes before and after that function call in the code was made. This mapping between component and connector views and module views allows us to see how the interfaces and components of the system work in the code to change the state of the system. 
