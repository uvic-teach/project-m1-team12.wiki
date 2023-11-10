To break up the development of EasyLife, milestones 3 and 4 have been assigned goals for what should be made during the two sprints. To meet these development goals, each microservice is implementing one use case per microservice.
## Milestone 3
### Messaging Microservice
For Milestone 3, the goal for the messaging microservice is to implement the Resident Message use case. The scope for this is to have a resident be able to select another resident, and send/receive messages to/from that other resident. This will be done using the observer pattern.

#### Achieved during Milestone 3:
During Milestone 3, the Resident Message use case was largely implemented as users can send and receive messages, however, the chats do not update in real time. The scope for live messaging is being pushed to milestone 4.

### Resident Management Microservice
Our goals for Milestone 3 for the resident management microservice was to implement the create user use case. This involves being able to log into the system and being able to register a new resident. Once this use case is completed all users will be able to log in and admin users will be able to create a new user if that user doesn't already exist. This action will be completed using the factory design pattern.

### Events Microservice
The use case that was expected to be implemented for the Events Microservice for Milestone 3 was the ability for administrators to add a calendar or meal event. Once fully implemented, administrators will be able to create an event by setting a name, start date and time, end date and time, and specifying whether or not this is a meal event using a form. Once they submit this form, the event will be added to the Events database. This implementation will be using the promise design pattern to coordinate asynchronous operations with the database.

#### Achieved during Milestone 3:
Upon the completion of Milestone 3, we were able to successfully implement the add event use case for the Events Microservice. Currently, anyone can add a calendar event from the frontend of the EasyLife application and it will show up in the Events database. We will make sure that only administrators can add events in Milestone 4.

## Milestone 4
### Messaging Microservice
For Milestone 4, the goal for the messaging microservice is to implement the Administrator Broadcast use case, and implement Ably as a service.

#### Adjustments after Milestone 3:
After Milestone 3, the scope of Milestone 4 was increased to include the ability have chats occur in real time, which will be facilitated by the existing goal of using Ably.

### Resident Management Microservice
For Milestone 4 our goal is to implement the delete user use case using the factory design pattern. 

#### Adjustments after milestone 3: 

### Events Microservice
For Milestone 4, the goal was to implement the check event schedule use case using the promise design pattern.

#### Adjustments after milestone 3:
In milestone 3, the goal was achieved to allow users to add calendar events. Therefore, milestone 4 has no changes necessary, and will consist of implementing the use case allowing residents to check the events schedule.
