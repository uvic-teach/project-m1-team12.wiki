# Messaging Microservice

## Resident Messaging State Diagram

![image](https://github.com/uvic-teach/project-m1-team12/assets/63079400/5266ae31-c23f-4093-bc29-f4f5ea0ff86f)

### Resident Messaging Textual Description

For Resident messaging, the state diagram operates starting under the assumption that no open channel exists. When a channel is first created, we await a channel to be returned. Once a channel exists, the resident can write and publish a message. This occurs in its own composite state where new messages are polled for, and when an unpublished message is found, it writes it to the channel. The channel can remain open indefinitely, receiving and publishing messages from any connected residents. Once enough residents detach from the channel and only one remains, the channel then closes.

# Events Microservice

## Adding Events State Diagram

![image](https://github.com/uvic-teach/project-m1-team12/blob/98ca433a311f2534b287d71222c74c2b76019114/Milestone3/StateDiagrams/StateMachineEventsMicroservice.png)

### Adding Events Textual Description

For adding events, the state diagram describes the states the user interacts with and the transitions between them. The initial state represents the main page for the EasyLife application. When the user clicks on the calendar button, it brings up the calendar view, which has a button to add events. Clicking the button to add events brings the user to an adding event form. From this form, if the user clicks submit and all required fields have been filled without errors, the event gets added to the database and the form page to add events is reloaded. When the user wants to add no more events, they navigate back to the calendar view by clicking the back button.

# Resident Management Microservice

## Register Resident
![StateMachineResidentManagement](https://github.com/uvic-teach/project-m1-team12/assets/31667119/4025404e-43b5-486a-8c3d-1ecd317f08dd)

### Register Resident Textual Description

For the Register Resident state diagram, the token starts at the login page where the admin can enter their login information to proceed. The system will verify the admin's information and either stay in the login state or go to the homepage state if it's invalid or valid respectively. When the admin clicks the create new user button, the system will go to the create new user state. Once all the information is entered, the admin will submit the information and if the information is invalid, it will stay in the create new user state, whereas if it is valid, it will go back to the homepage state. Then, the admin can choose to logout and close the application.