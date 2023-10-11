# Component Diagram
<img width="393" alt="Screenshot 2023-10-11 at 3 11 16 PM" src="https://github.com/uvic-teach/project-m1-team12/assets/72957712/bb146d90-1561-4a99-966e-3d4fa78ba5b0">



# Events Microservice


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



* _month _(String): Month in DateTimeFormat

**Preconditions:**



* The _month_ parameter must be a valid string that identifies the month

**Postconditions:**



* Returns an _Event[]_ containing events for the specified month

**Error Handling:**



* 400 Bad Request: If the _month _parameter is not a valid month identifier, an error is returned


### getWeekEvents


#### Syntax


```
getWeekEvents(week: string): Event[]
```



#### Semantics

The getWeekEvents operation retrieves a list of events for a specified week. 

**Parameters:**



* _week _(String): Week in DateTimeFormat

**Preconditions:**



* The _week_ parameter must be a valid string that identifies the week

**Postconditions:**



* Returns an _Event[] _containing events for the specified week

**Error Handling:**



* 400 Bad Request: If the _week _parameter is not a valid week identifier, an error is returned


### getDayEvents


#### Syntax


```
getDayEvents(day: string): Event[]
```



#### Semantics

The getDayEvents operation retrieves a list of events for a specified day. 

**Parameters:**



* _day _(String): day in DateTimeFormat

**Preconditions:**



* The _day _parameter must be a valid string that identifies the day

**Postconditions:**



* Returns an _Event[] _containing events for the specified day

**Error Handling:**



* 400 Bad Request: If the _day _parameter is not a valid day identifier, an error is returned


### addEvent


#### Syntax


```
addEvent(event: Event) : Promise<void>
```



#### Semantics

The addEvent operation adds a new event to the Events Database.

**Parameters:**



* _event _(Event): Event object to be added

**Preconditions:**



* The _event _parameter must be a valid Event object

**Postconditions:**



* Adds event to the Events Database

**Error Handling:**



* 400 Bad Request: The _event _parameter is not a valid Event object
* 500 Internal Server Error: Event could not be added to the database


### deleteEvent


#### Syntax


```
deleteEvent(event: Event) : Promise<void>
```



#### Semantics

The deleteEvent operation deletes an event from the Events Database. 

**Parameters:**



* _event _(Event): Event object to be deleted

**Preconditions:**



* The _event _parameter must be a valid Event object

**Postconditions:**



* Removes event from Event Database

**Error Handling:**



* 400 Bad Request: The _event _parameter is not a valid Event object
* 500 Internal Server Error: Event could not be deleted from the database


### modifyEvent


#### Syntax


```
modifyEvent(oldEvent: Event, updatedEvent: Event) : Promise<void>
```



#### Semantics

The modifyEvent operation modifies the event details for a specific event.

**Parameters:**



* _oldEvent _(Event): Event object to be updated
* _updatedEvent _(Event): Event object to replace old event with

**Preconditions:**



* The _oldEvent _parameter must be a valid Event object
* The _updatedEvent _parameter must be a valid Event object

**Postconditions:**



* Updates event details in Events Database

**Error Handling:**



* 400 Bad Request: The _oldEvent _or _updatedEvent _parameter is not a valid Event object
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
* _eventName: _This is the name of the event
* _startDateTime: _This is the date and time the event starts
* _endDateTime: _This is the date and time the event ends
* _isMealEvent: _This defines whether or not the event is a meal event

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