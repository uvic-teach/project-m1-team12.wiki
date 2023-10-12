# System Description

EasyLife is an app/website that residents can use for all aspects of their life in the retirement home. The UI is designed to be intentionally simple, with large fonts and simple icons to improve usability for seniors who are visually impaired or simply technologically inept. There are 5 main features:

**Dining Options:** EasyLife allows residents to click a “Menu” option from the main menu and view the  meal choices for the day. Clicking any one of these options provides a brief description of the meal, along with any allergens. On the admin side, staff with the admin role can add, delete, and modify the meal events.

**Calendar:** Clicking the “Events” button from the main menu will bring the resident to a weekly calendar, which can also be seen in a daily, weekly or monthly view. This calendar will show all events going on in the home, and provide descriptions when clicked on. From the admin side, staff will have the option to create / edit / delete events from the calendar.

**Chat:** Clicking the chat icon will bring the user to a chat menu - showing a list of residents, a list of staff (who have messaging turned on), and a search bar. From here, residents can find who they want to chat with and click their name. This will then bring up a text-like interface, allowing text-only messaging. Staff will also be included in this chat feature, however they will be able to choose whether or not they are visible to residents in the chat interface.

**Alerts:** The app will also have an alert feature in the form of a big red button on the home page of the app. Clicking this will push a notification to the administration and to any nurses assigned to the resident.

**Notifications:** The app will also have a notifications feature. The administration will be able to send out notifications to all the residents and/or staff through the app. Notifications will also be used to notify individual residents and their nurses that their prescription, medication etc. has run out and that attention is required. It will do this by linking with third party resources like the Canadian health record system.

For the application sign up, only the administration will be able to create, modify or delete accounts. There will be no public facing registration form. All accounts must be created through the admin panel, including staff accounts. From there the admin can set either roles to admin or resident, change names and passwords, etc. For other users to join the app, they will be given a username and password from the admin team to login. The idea is for the front desk of the home to have admin, and for residents to be able to come to the front desk for help when they need it.

# Use Case Diagrams Textual (THIS IS OLD, NEED TO CHANGE!!!!)
| Use Case | 1. Resident_Messaging |
| --- | --- |
| Description | Resident wants to message another resident |
| Actors | Resident |
| Assumptions | Resident knows the first and last name of the Resident they want to message  |
| Steps | 1. Resident logs into system <br/> 2. Resident selects the messaging icon <br/> 3. Resident selects another resident to message <br/> 4. Resident types out a message <br/> 5. Resident sends the message  |
| Variations | |
| Non Functional  | Performance Mean: A message sent to another resident, should be sent to the other resident within 1 second |
| Issues | Should there be other mediums of messages a resident can send to another resident? (ie. images, audio, video, etc.) |

| Use Case | 2. Resident_Check_Event_Schedule |
| --- | --- |
| Description | Resident wants to check upcoming events for a specific time period  |
| Actors | Resident |
| Assumptions | Resident knows the time period they want to check upcoming events for  |
| Steps | 1. Resident logs into system <br/> 2. Resident selects Event Calendar <br/> 3. Resident selects time period (day, week, month) to check events for|
| Variations | |
| Non Functional  | |
| Issues | How can we create a simple and intuitive interface to allow seniors to effectively navigate the upcoming events for a certain time period? |

| Use Case | 3. Check_Medical_Information |
| --- | --- |
| Description | Nurse wants to check Resident's medical information  |
| Actors | Nurse |
| Assumptions | The nurse has an account with the correct privileges |
| Steps | 1.  Nurse logs in to their account <br/> 2. Nurse searches for resident <br/> 3. Nurse selects who's medical information they wish to check <br/> 4. Nurse selects dropdown for relevant medical information <br/> 5. Nurse reads relevant medical information |
| Variations | |
| Non Functional  | |
| Issues | How can we make a simple resident search system to make finding information hassle-free |

| Use Case | 4. Select_Dinner_Option |
| --- | --- |
| Description | Resident wants to see what the dinner options are and selects the meal they want. |
| Actors | Resident |
| Assumptions | The cook has already added the daily meal plan |
| Steps | 1. Resident turns on device <br/> 2. Resident clicks daily meal plan <br/> 3. Resident clicks dinner <br/> 3.1 Three options pop up on screen  <br/> 4. Resident clicks the dinner they are interested in <br/> 4.1 A short description of the meal pops <br/> 4.2 Allergy warnings pop up <br/> 5. Resident goes back to the other meals <br/> 6. Resident picks another meal <br/>  7. Resident selects the “I want this” button <br/> 8. Resident picks a time <br/> 9. Resident clicks done|
| Variations | |
| Non Functional  | |
| Issues | How can we make a simple but intuitive back button for the residents to see if they don't want a specific meal? |

| Use Case | 5. Add_Meals |
| --- | --- |
| Description | Cook wants to add daily meal options |
| Actors | Cook |
| Assumptions | Cook knows what meals are being offered and has correct permissions |
| Steps | 1. Cook logs into system <br/> 2. Cook chooses Menu option on home screen <br/> 3. REPEAT <br/> 3.1 Cook selects day they want to update <br/> 3.2 Cook selects which meal of the day to update <br/> 3.3 Cook adds up to 3 different options for that meal <br/> UNTIL Cook has entered all menu options. <br/> 4. Cook saves menu <br/> 5.1 cook logs out of system |
| Variations | #3.1: cook adds menu options or cook updates existing options or cook deletes an existing option|
| Non Functional  | |
| Issues | How do residents get notified when a menu option is updated? When is the deadline to finalize meal options before the meal is served? |

| Use Case | 6. Update_Schedule |
| --- | --- |
| Description | Admin wants to update schedule |
| Actors | Admin  |
| Assumptions | Admin has the correct and updated schedule for the upcoming events |
| Steps | 1. Admin logs on to system <br/> 2. Admin selects calendar button on home screen <br/> 3. Admin Chooses to add events to calendar <br/> 4. Admin Selects which day they want to update <br/> 5. Admin add events to that calendar day <br/>  6. Admin Saves the Changes <br/> 7. Admin Logs out of the system |
| Variations | #5: Admin can add event or Admin can update an existing event or Admin deletes existing event |
| Non Functional  |  |
| Issues | How do the residents get notified of an event being changed? How late can an event get updated before it is scheduled to occur? |

| Use Case | 7. Administrator_Add/Remove_Resident |
| --- | --- |
| Description | The administrator wants to add a resident to the system |
| Actors | Admin |
| Assumptions | Admin knows information for the resident they want to add to the system. |
| Steps | 1. Admin logs on to system <br/> 2. Admin selects User Admin button on home screen  <br/> 3. Admin clicks the manage resident button <br/> 4. Admin clicks the Add Resident Button  <br/> 5. Admin adds a new resident  <br/> 6. Admin presses “confirm” button  <br/> 7. Admin saves the changes  <br/> 8. Admin logs out of the system |
| Variations |#4 and #5: Admin can add a resident or Admin can remove a resident|
| Non Functional  | |
| Issues | What information should an admin have to enter to register a resident? |

| Use Case | 8. Administrator_Announcement |
| --- | --- |
| Description | Administrator wants to send an announcement/notification to all residents |
| Actors | Admin, Resident |
| Assumptions | Admin has an announcement to broadcast and the system is on |
| Steps | 1. Admin logs into the system <br/> 2. Admin selects the Send Announcement Button <br/> 3. Admin inputs the announcement text <br/> 4. Admin selects Send <br/> 5. Admin confirms they want to send <br/> 6. System sends the announcement to all residents|
| Variations | 4. Admin selects Cancel |
| Non Functional  | |
| Issues | Should the admin be able to target specific users? |

# Resident Use Case Diagram
<img width="784" alt="Screenshot 2023-10-11 at 3 01 51 PM" src="https://github.com/uvic-teach/project-m1-team12/assets/72957712/5521bb1e-2949-41bf-a5eb-4ea83f7f723d">

# Component Connector Diagram
Here is an overview of the microservices part of the EasyLife system. To see details about the following microservices, follow the link:
- [Events Microservice] (https://github.com/uvic-teach/project-m1-team12/wiki/Events-Microservice#component-diagram)
- Messaging Microservice
- Resident Management Microservice 
<img width="660" alt="Screenshot 2023-10-11 at 3 03 06 PM" src="https://github.com/uvic-teach/project-m1-team12/assets/72957712/b3811234-a104-42be-b73c-1baa3ceaf81c">
