# Component Diagram
<img width="393" alt="Screenshot 2023-10-11 at 3 11 16 PM" src="https://github.com/uvic-teach/project-m1-team12/assets/72957712/bb146d90-1561-4a99-966e-3d4fa78ba5b0">



# Events Microservice Textual Description


## Interface Identity

The main interface in the Events Service component of the EasyLife system is the **CalendarEvents** interface. This interface encapsulates all of the resources required for the backend functionality of viewing, adding, removing, and updating calendar and meal events. 


## Resources

There are 6 different resources that are part of the CalendarEvents interface:



* getMonthEvents(month: string): Event[]
* getWeekEvents(week: string): Event[]
* getDayEvents(day: string): Event[]
* addEvent(event: Event): Promise&lt;void>
* deleteEvent(event: Event): Promise&lt;void>
* modifyEvent(oldEvent: Event, updatedEvent: Event): Promise&lt;void>

The following provides more details about each of the resources in the CalendarEvents interface.


### getMonthEvents


#### Syntax


```
getMonthEvents(month: string): Event[]
```



#### Semantics

The getMonthEvents operation retrieves a list of events for a specified month. 

**Parameters:**



* _month_(String): Month in DateTimeFormat

**Preconditions:**



* The _month_ parameter must be a valid string that identifies the month

**Postconditions:**



* Returns an _Event[]_ containing events for the specified month

**Error Handling:**



* 400 Bad Request: If the _month_ parameter is not a valid month identifier, an error is returned


### getWeekEvents


#### Syntax


```
getWeekEvents(week: string): Event[]
```



#### Semantics

The getWeekEvents operation retrieves a list of events for a specified week. 

**Parameters:**



* _week_(String): Week in DateTimeFormat

**Preconditions:**



* The _week_ parameter must be a valid string that identifies the week

**Postconditions:**



* Returns an _Event[]_ containing events for the specified week

**Error Handling:**



* 400 Bad Request: If the _week_ parameter is not a valid week identifier, an error is returned


### getDayEvents


#### Syntax


```
getDayEvents(day: string): Event[]
```



#### Semantics

The getDayEvents operation retrieves a list of events for a specified day. 

**Parameters:**



* _day_(String): day in DateTimeFormat

**Preconditions:**



* The _day_parameter must be a valid string that identifies the day

**Postconditions:**



* Returns an _Event[]_ containing events for the specified day

**Error Handling:**



* 400 Bad Request: If the _day_ parameter is not a valid day identifier, an error is returned


### addEvent


#### Syntax


```
addEvent(event: Event) : Promise<void>
```



#### Semantics

The addEvent operation adds a new event to the Events Database.

**Parameters:**



* _event_(Event): Event object to be added

**Preconditions:**



* The _event_parameter must be a valid Event object

**Postconditions:**



* Adds event to the Events Database

**Error Handling:**



* 400 Bad Request: The _event_ parameter is not a valid Event object
* 500 Internal Server Error: Event could not be added to the database


### deleteEvent


#### Syntax


```
deleteEvent(event: Event) : Promise<void>
```



#### Semantics

The deleteEvent operation deletes an event from the Events Database. 

**Parameters:**



* _event_(Event): Event object to be deleted

**Preconditions:**



* The _event_parameter must be a valid Event object

**Postconditions:**



* Removes event from Event Database

**Error Handling:**



* 400 Bad Request: The _event_ parameter is not a valid Event object
* 500 Internal Server Error: Event could not be deleted from the database


### modifyEvent


#### Syntax


```
modifyEvent(oldEvent: Event, updatedEvent: Event) : Promise<void>
```



#### Semantics

The modifyEvent operation modifies the event details for a specific event.

**Parameters:**



* _oldEvent_(Event): Event object to be updated
* _updatedEvent_(Event): Event object to replace old event with

**Preconditions:**



* The _oldEvent_ parameter must be a valid Event object
* The _updatedEvent_ parameter must be a valid Event object

**Postconditions:**



* Updates event details in Events Database

**Error Handling:**



* 400 Bad Request: The _oldEvent_ or _updatedEvent_ parameter is not a valid Event object
* 500 Internal Server Error: Could not modify the event


## Data types and constants

The CalendarEvents interface depends on the Event interface which defines the structure of an Event. The Event interface consists of the following parameters:


```
interface Event {
  eventId: string;
  eventName: string;
  startDateTime: string;
  endDateTime: string;
  isMealEvent: boolean;
}
```


Each of the parameters part of the interface have an important role in the event:



* _eventId_: This is a unique identifier for the event generated from the Events Database
* _eventName_: This is the name of the event
* _startDateTime_: This is the date and time the event starts
* _endDateTime_: This is the date and time the event ends
* _isMealEvent_: This defines whether or not the event is a meal event

## Error handling

There are two main errors that can be raised from multiple resources on the interface, a 400 Bad Request and a 500 Internal Server Error.

If an incorrect or unrecognized data type is passed through any of the resources, a 400 Bad Request error will be returned.

A 500 Internal Server Error occurs when there is some problem in the database when adding, deleting, or modifying an event.

## Variability

The Events interface does not introduce a lot of variability in how parameters are configured. The interface’s main purpose is to provide functionality that allows users to view different events in a daily, weekly, and monthly calendar view, as well as add, delete, and modify events.


## Quality attribute characteristics


### Performance

The CalendarEvents interface aims to provide fast response times to retrieve, remove, and modify events. In order to have a fast response time, getMonthEvents, getWeekEvents, and getDayEvents return an Event[] within 1 second.

Operations that involve modifications to the Events Database like the addEvent, deleteEvent, and modifyEvent should complete within 3 seconds. 


### Availability

Users should have consistent access to the CalendarEvents; therefore, the CalendarEvents should maintain 99% uptime. 

## Rationale and design issues

The design of the Events interface is guided by common practices and industry standards to make it easy for developers to understand and use. There was also a decision to use a standardized DateTimeFormat for the date and time parameters of an event. This promotes consistency and avoids ambiguity with any date and time representations.

The interface has also been designed for modularity and maintainability. Each event related operation has been split into a different resource: _getMonthEvents_, _getWeekEvents_, _getDayEvents_, _addEvent_, _deleteEvent_, and _modifyEvent_. This also allows for the interface to easily have functionality added to it if needed. 


## Usage guide

Here are some examples of how to use some of the resources in the Events interface written in TypeScript.


### getMonthEvents


```
eventsService.getMonthEvents('2023-10').then(events => {});
```



### getWeekEvents


```
eventsService.getWeekEvents('2023-10-09').then(events => {}); 
// will return events for the next seven days
```



### getDayEvents


```
eventsService.getDayEvents('2023-10-09').then(events => {});
```



### addEvent


```
const lunchEvent: Event = {
    eventId: '1234',
    eventName: 'Breakfast: poached eggs and toast',
    startDateTime: '2023-10-09T09:00:00',
    endDateTime: '2023-10-09T11:00:00',
    isMealEvent: true
};

eventsService.addEvent(lunchEvent).then(() => {});
```



### deleteEvent


```
const lunchEvent: Event = {
    eventId: '1234',
    eventName: 'Breakfast: poached eggs and toast',
    startDateTime: '2023-10-09T09:00:00',
    endDateTime: '2023-10-09T11:00:00',
    isMealEvent: true
};

eventsService.deleteEvent(lunchEvent).then(() => {});
```

### modifyEvent


```
const oldLunchEvent: Event = {
    eventId: '1234',
    eventName: 'Breakfast: poached eggs and toast',
    startDateTime: '2023-10-09T09:00:00',
    endDateTime: '2023-10-09T11:00:00',
    isMealEvent: true
};

const newLunchEvent: Event = {
    eventId: '1234',
    eventName: 'Breakfast: granola and fruit',
    startDateTime: '2023-10-09T09:00:00',
    endDateTime: '2023-10-09T11:00:00',
    isMealEvent: true
};

eventsService.modifyEvent(oldLunchEvent, newLunchEvent).then(() => {});

```
# Sequence Diagrams

These are the sequence diagrams that describe two of the use cases that are implemented with the events microservice.

## Sequence Diagram: Resident_Check_Event_Schedule

<img width="690" alt="Screenshot 2023-10-11 at 3 22 48 PM" src="https://github.com/uvic-teach/project-m1-team12/assets/72957712/186df2bf-48da-4708-aa2b-54d586c8593a">

**Description:**

This sequence diagram depicts the process of a resident checking the event schedule for a specific time period.

1. **Initiation:** The resident begins the sequence by signaling the frontend application to check the event schedule by navigating to the calendar from the main menu.
2. **Select Event Calendar View:** The resident selects to view the events in a day, week, or month.
3. **Fetching Events:** Based on the choice the resident made, the frontend application communicates with the Events Service to retrieve the events for the selected period.
4. **Display results:** Once the Events service has returned the events for the time period chosen, the frontend application displays the events to the resident.

Steps 3 and 4 are in an assert fragment which illustrates that an error will be thrown if there were any issues with making the request for the events list or retrieving it from the Events Database.

## Sequence Diagram: Add_Meal

<img width="762" alt="Screenshot 2023-10-11 at 3 25 14 PM" src="https://github.com/uvic-teach/project-m1-team12/assets/72957712/c74c9bd8-9f9d-419e-b221-3797d1340a8c">

**Description:**

This sequence diagram illustrates the sequence of actions a cook follows to add a meal event to the events database.

1. **Initiation:** This sequence begins by the cook viewing the meal calendar on the frontend application by navigating to the calendar from the main menu and selecting meals. 
2. **Event Details Entry:** The cook provides details of the meal event, which includes the meal description and the date and time the meal is served. This information is relayed to the frontend application.
3. **Adding the Event:** The frontend application sends the event details to the Events Service as an Event object to be added as a new meal event to the Events Database.
4. **Confirmation:** Once the meal event is added to the system, the Events Service sends a confirmation message to the frontend application, and informs the cook that the meal has been added.

# Deployment Diagram
Below is an image of the Events Microservice deployment diagram. As described in more [here](https://github.com/uvic-teach/project-m1-team12/wiki/Milestone-2#deployment-description), the EasyLife frontend can be viewed on the browser. Everything related to events is encapsulated within the Events Microservice which is using an express server within a docker container. This allows for scalability, portability, and efficient resource utilization. Docker allows us to package our application and its dependencies, providing consistency across various environments. It also helps in deploying and managing the microservice in any environment. Express simplifies the process of creating robust and performant web services, making it an ideal choice for our events microservice.

<img width="283" alt="Screenshot 2023-10-11 at 3 25 57 PM" src="https://github.com/uvic-teach/project-m1-team12/assets/72957712/e7e24f6a-4063-46ac-a19e-f231f76132a2">
All three microservices are express servers which are being run inside of docker containers. The docker containers are hosted using [fly.io](https://fly.io/). The hosted instances of the microservers can be found here for [events](https://events-microservice.fly.dev/), [login](https://login-microservice.fly.dev/) and [messaging](https://messaging-microservice.fly.dev/).

