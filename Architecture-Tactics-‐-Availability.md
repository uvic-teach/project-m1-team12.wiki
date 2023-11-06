# Availability Tactics Checklist

### Allocation of Responsibility
Which units need to be available? (highly?)
* The resident management microservice (specifically the database and logging in)
Who detects/repairs/prevents failures
* Each microservice has its own error handling to detect and notify developers of failures
* Developers are responsible for repairing reported failures
* Failures are prevented by implementing availability tactics (yet to be chosen)

### Coordination Model
Who coordinates work under faulty conditions?
* Each member of our team is responsible for a microservice. When a microservice, or an aspect of a microservice encounters faulty conditions, the sub-team responsible for the microservice should coordinate, distribute, and resolve the problem.
Who coordinates, repairs, and reintroduces?
* The same developers who coordinate work under faulty conditions.

### Data Model
What data needs to be highly available?
* The data that needs to be highly available is the user info including the user ID, events from the calendar, and messages from the messaging service
What failures may arise from data unavailability/incorrectness?
* Failures related to data unavailability or incorrectness may lead to users not being able to log in, admins not being able to add, remove, or modify user data, calendar data being unavailable, incorrect events being added, messages being sent to the wrong users.
Can faulty data be ignored, cached, recovered?
* Yes the data can be recovered based on the microservice in question. For the resident data, an administrator will need to manually repair or replace it, where as for the messaging microservice, there is a refresh command that will gather all messaging history and this will fix any issues.

### Mapping Among Elements
Which artifacts may produce faults?
* Any data moving between microservices could have been corrupted by the network.
How can they be reconfigured?
* There is error checking at all api endpoints for properly formatted input
How quickly?
* As fast as the network allows 

### Resource Management
What resources need to be available? (Highly?)
* The user database must be highly available as all microservices rely on it for managing user ids
Can we predict unavailability?
* No, as the database is being hosted on MongoDB, which offers 99.995% availability. Any downtime would be unpredictable.

### Binding Time
Is the availability plan working for all variations to choose from?
* Yes, based on the relative simplicity of the system, the plan will work for all variations of use.
What about binding mechanisms availability?
* All microservices are able to bind to the front end and transfer data between themselves with high availability and speed due to the chosen technologies.

### Choice of technology
What choices did we make in terms of technology?
* For the front end, Vercel is being used for hosting
* Next.js is used to build the website
#### Messaging Microservice 
* Ably is being used for live messaging
* Fly.io for hosting
#### Resident Management Microservice
* Use MongoDB Atlas for the database
* Fly.io for hosting
#### Events Microservice
* Using Supabase for the database
* Fly.io for hosting

Are certain failures introduced with the technologies?
* Ably advertises 99.999% availability so this does not introduce failures, as Fly.io only offers 99.9% availability. This could introduce failures if the hosting service goes down. 
* MongoDB Altal offers a uptime SLA of 99.995% across all cloud providers
* Supabase advertises a 99.97% uptime. If this fails, it could deny access to the events microservice's features.

## Selected Tactics

### Messaging Microservice - Retry

To ensure that the messaging service remains available, it implements the Retry tactic to recover from any faults that arise. Specifically it uses the Preparation and Repair group to introduce redundancy. Since the channel and database are the source of truth, all clients assume that any failure in retrieving messages is transient, and will retry its fetch history operation to try and get the correct data. This polls until data is received, or a defined timeout period is reached, at which point the client will stop attempting to fetch the data and provide an error to the user to contact an administrator.

### Resident Management Microservice - Exception Handling

In the resident management microservice we have chosen to use exception handling. We will keep our microservice available by ensuring all exceptions are handled and they don't interrupt the availability of our service if one does occur. 

## Design Manifestation

### Messaging Microservice

In implementing the Retry tactic, if there is an error fetching data from the channel, the client will enter a polling state. If no data is received after the set amount of retries, the client produces an error message to contact an administrator, as there is evidence of an issue with the channel or message database.

## Test Plans

### Messaging Microservice

To test that the retry mechanism works, the following test plan has been devised:
| Test Scenario| Procedure | 
| --- | --- |
|Regular Operation | The client attempts to fetch the message history from the channel and receives the data |
|Retry Succeeds| The client attempts to fetch the message history from the channel and fails to receive the data. After a number of retries below the timeout threshold, the client successfully fetches the data from the channel. |
|Retry Fails | The client attempts to fetch the message history from the channel and fails to receive the data. After the maximum number of retries have occurred, the client stops requesting data and outputs an error message. |
