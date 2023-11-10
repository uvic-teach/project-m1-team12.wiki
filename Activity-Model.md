# Messaging Microservice

## Resident Messaging Activity Diagram

![image](https://github.com/uvic-teach/project-m1-team12/assets/63079400/247558b6-8d48-4ebc-b53d-d4d5991527b1)


### Resident Messaging Textual Description

For Resident messaging, the activity diagram has three swim lanes, one for each actor in the activity. The token starts with Resident 1, who creates a channel with Resident two. This flow then passes the token to the channel which is created, and then splits the token with a fork, allowing both residents to connect to the newly created channel. Once it has acknowledgement that both residents are connected, a join occurs, generating a new outgoing token to facilitate messaging on that channel.
At this point, there is an implicit fork and the control token is available at both edges based on the situation. Here we consider each path:
* No messages are sent, resulting in the end of the activity
* A message is written and posted to the channel
Here, a merge occurs that handles the flows from later processes. There is a decision that polls for new messages, and when one is received it delivers a notification to the other actors in the activity. Based on these notifications, the main loop of the activity repeats.
Once no further messages are sent, the activity ends.

# Events Microservice

## Adding Events Activity Diagram

![image](https://github.com/uvic-teach/project-m1-team12/blob/98ca433a311f2534b287d71222c74c2b76019114/Milestone3/ActivityDiagrams/ActivityDiagramEventsMicroservice.png)


### Adding Events Textual Description
The use case for adding an event to the events database can be represented as an activity diagram as shown above with three swim lanes. The three swim lanes represent the actions performed by the User, Front-end and Events Service. 

The activity diagram begins in the User swim lane. The user starts by selecting the Calendar option from the home screen of the application. After the user selects the Calendar option, the front-end to displays the calendar page which has a button called "Add Event". At this point the user can either click on the "Back" button to go back to the Calendar page, or they can click on the "Add Event" button to add an Event. If they click the "Back" button, the user will return to the Calendar page and terminate its action of adding a new event to the calendar. 

If the user clicks on the "Add Event" button, they choose to add a new event. Upon this action, the front-end displays a form for the user to fill out. After filling out the form and clicking submit, the front-end application checks to make sure that all of the form fields have been filled out correctly. If all or some of the form fields are invalid, the user is shown an error message indicating what form fields they need to fix. If all the form fields are valid, the front-end posts the event details filled out as an object to the Events Service. 

Next, the Events Service invokes the addEvent procedure, in order to insert the event into the database. If the event is successfully added to the database a success is logged, otherwise an error is logged. The result of this operation is displayed to the user on the front-end, and then they are shown the "Add Event" form again. The user can choose to add another event, or go click the "Back" button to the Calendar page.

# Resident Management

## Register Resident Activity Diagram

![ResidentRegisterActivityDiagram](https://github.com/uvic-teach/project-m1-team12/assets/31667119/aa16277a-a5ef-4f83-b0ca-f9188459d0ed)

To be Continued...
