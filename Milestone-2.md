# System Description

EasyLife is an app/website that residents can use for all aspects of their life in the retirement home. The UI is designed to be intentionally simple, with large fonts and simple icons to improve usability for seniors who are visually impaired or simply technologically inept. There are 5 main features:

**Dining Options:** EasyLife allows residents to click a “Menu” option from the main menu and view the  meal choices for the day. Clicking any one of these options provides a brief description of the meal, along with any allergens. On the admin side, staff with the admin role can add, delete, and modify the meal events.

**Calendar:** Clicking the “Events” button from the main menu will bring the resident to a weekly calendar, which can also be seen in a daily, weekly or monthly view. This calendar will show all events going on in the home, and provide descriptions when clicked on. From the admin side, staff will have the option to create / edit / delete events from the calendar.

**Chat:** Clicking the chat icon will bring the user to a chat menu - showing a list of residents, a list of staff (who have messaging turned on), and a search bar. From here, residents can find who they want to chat with and click their name. This will then bring up a text-like interface, allowing text-only messaging. Staff will also be included in this chat feature, however they will be able to choose whether or not they are visible to residents in the chat interface.

**Alerts:** The app will also have an alert feature in the form of a big red button on the home page of the app. Clicking this will push a notification to the administration and to any nurses assigned to the resident.

**Notifications:** The app will also have a notifications feature. The administration will be able to send out notifications to all the residents and/or staff through the app. Notifications will also be used to notify individual residents and their nurses that their prescription, medication etc. has run out and that attention is required. It will do this by linking with third party resources like the Canadian health record system.

For the application sign up, only the administration will be able to create, modify or delete accounts. There will be no public facing registration form. All accounts must be created through the admin panel, including staff accounts. From there the admin can set either roles to admin or resident, change names and passwords, etc. For other users to join the app, they will be given a username and password from the admin team to login. The idea is for the front desk of the home to have admin, and for residents to be able to come to the front desk for help when they need it.

# Use Case Diagrams Textual 

<table>
  <tr>
   <td>
Use Case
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
   <td>Resident, Messaging Database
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
   <td>Resident, Events Database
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
   <td>Performance Mean: Events should be acquired from the Database and displayed to the user in under 3 seconds
   </td>
  </tr>
  <tr>
   <td>Issues
   </td>
   <td>How can we create a simple and intuitive interface to allow seniors to effectively navigate the upcoming events for a certain time period?
   </td>
  </tr>
</table>



<table>
  <tr>
   <td>Use Case
   </td>
   <td>3. Add_Meals
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>Admin wants to add meal events
   </td>
  </tr>
  <tr>
   <td>Actors
   </td>
   <td>Admin, Events Database
   </td>
  </tr>
  <tr>
   <td>Assumptions
   </td>
   <td>Admin knows what meals are being offered and has correct permissions
   </td>
  </tr>
  <tr>
   <td>Steps
   </td>
   <td>
<ol>

<li>Admin logs into system

<li>Admin chooses Menu option on home screen

<li>REPEAT 
<ol>
 
<li>Admin selects day they want to update
 
<li>Admin selects which meal of the day to update
 
<li>Admin adds up to 3 different options for that meal
    UNTIL Admin has entered all menu options.
<ol>

<li>Admin saves menu

<li>Admin logs out of system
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
   <td><strong>#3c</strong>: Admin adds menu options <strong>or</strong> Admin updates existing options <strong>or</strong> Admin deletes an existing option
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



<table>
  <tr>
   <td>Use Case
   </td>
   <td>4. Update_Schedule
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
   <td>Admin, Events Database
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



<table>
  <tr>
   <td>Use Case
   </td>
   <td>5. Create_Resident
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
   <td><strong>#4 and #5</strong>: Admin can add a resident <strong>or</strong> Admin user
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



<table>
  <tr>
   <td>Use Case
   </td>
   <td>6. Delete_Resident
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>The administrator wants to delete a resident from the system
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

<li>Admin clicks the delete Resident Button

<li>Admin selects existing Resident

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
   <td><strong>#4 and #5</strong>: Admin can delete a resident <strong>or</strong> admin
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



<table>
  <tr>
   <td>Use Case
   </td>
   <td>7. Administrator_Announcement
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
   <td>Admin, Resident, Messaging Database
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

# Resident Use Case Diagram
<img width="784" alt="Screenshot 2023-10-11 at 3 01 51 PM" src="https://github.com/uvic-teach/project-m1-team12/assets/72957712/5521bb1e-2949-41bf-a5eb-4ea83f7f723d">

# Component Connector Diagram
Here is an overview of the microservices part of the EasyLife system. To see details about the following microservices, follow the link:
- [Events Microservice](https://github.com/uvic-teach/project-m1-team12/wiki/Events-Microservice#component-diagram)
- [Messaging Microservice](https://github.com/uvic-teach/project-m1-team12/wiki/Messaging-Microservice#component-diagram)
- [Resident Management Microservice](https://github.com/uvic-teach/project-m1-team12/wiki/Resident-Management-Microservice) 
<img width="660" alt="Screenshot 2023-10-11 at 3 03 06 PM" src="https://github.com/uvic-teach/project-m1-team12/assets/72957712/b3811234-a104-42be-b73c-1baa3ceaf81c">

# Deployment Description
Our main website is a [NextJS](https://nextjs.org) website which is being hosted on [Vercel](https://vercel.com) at [easylife-seng350.vercel.app](https://easylife-seng350.vercel.app). All three microservices are express servers which are being run inside of docker containers. The docker containers are hosted using [fly.io](https://fly.io). The hosted instances of the microservers can be found here for [events](https://events-microservice.fly.dev), [login](https://resident-management.fly.dev) and [messaging](https://messaging-microservice.fly.dev). We chose to all use express and fly.io in order to simplify our deployment process, which allows for easier hosting and is a stack everyone is familiar with. This also allows us to reduce work in the future by sharing things like bash scripts and github actions to deploy our services.
