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
In all of our API calls we handle potential exceptions through try/catch blocks. This stops potential exceptions from happening and causing harm to the availability of our system. If an error occurs that could cause an exception in a call to our microservice, it will get caught and handled, and dealt with accordingly as well as letting users know what happened at a high level to cause the error. 

### Events Microservice - Sanity Checking

The availability tactic that we have selected to use for the Events Microservice is Sanity Checking. This tactic ensures that event-related data being processed or stored is logical and expected data, resulting in that data later being logical and available when it is needed. 

The reason we decided to select sanity checking as our availability tactic is because it helps to ensure integrity in the data that is passed throughout the application. This prevents invalid data from being saved to the database or being used in computations. Furthermore, preventing invalid data from being processed also saves resources as data that does not pass the sanity check is not being employed. Lastly, sanity checking is a quick to implement early method to catch errors before they propagate into confusing bugs.

## Design Manifestation

### Messaging Microservice

In implementing the Retry tactic, if there is an error fetching data from the channel, the client will enter a polling state. If no data is received after the set amount of retries, the client produces an error message to contact an administrator, as there is evidence of an issue with the channel or message database. Currently the code retries 3 times before failing, with a 1 second delay between each try. This does mean that if the third try is the successful one the user will have a wait time upwards of 2 seconds, however this tradeoff is done to improve consistency of the application. The retry function is defined below, and all functions making async requests make use of it. There is further room for data validation in the try block, we could await the data, perform validation checks, and then throw an error unless the data is valid.

```
async function retry(fn: Function, retries = 3, delay = 1000) {
    for (let i = 0; i < retries; i++) {
        try {
            return await fn();
        } catch (error) {
            if (i === retries - 1) throw error;
            await new Promise(resolve => setTimeout(resolve, delay));
        }
    }
}
```



### Resident Management Microservice
In the implementation of the exception handling availability tactic, if there is an error fetching user info from the database, the exception is handled, and an error message is sent to the client. All exceptions are handled gracefully inside of a try-and-catch block, so if any step of the process produces an error, the correct response is shown, and the microservice remains available. In the example below, we try to log in a user, and different responses are given for each exception mase. If any of the info is entered incorrectly, the code will catch the error.

```
app.post('/user/login', async (req, res) => {
    try{
        const user =  await User.findOne({
            email: req.body.email, 
            password: req.body.password,
        })
        if(user){
            return res.json({status: 'ok', name: user.name, user: user})
        }else{
            res.json({status: 'user error', user:false})
        }
    }catch(err){
        res.json({status: 'error', error: err})
    }
    
})
```

### Events Microservice 

The Sanity Checking tactic is employed in our Events Microservice code in three significant ways: 



* All form fields are filled upon submission
* The event start date and time must be after the current date and time
* The event start date and time must be before the event end date and time

Firstly, when adding an event, our form ensures that all of the form fields have been filled out before submitting. The following code snippet demonstrates how we have ensured that all form fields are filled out before submission.


```
let missingFields = [];

if (!eventName) missingFields.push("event name");
if (!startDateTime) missingFields.push("start date & time");
if (!endDateTime) missingFields.push("end date & time");

if (missingFields.length) {
   setErrorMessage(`Please fill the following fields: ${missingFields.join(", ")}.`);
   return;
}
```


![image](https://github.com/uvic-teach/project-m1-team12/assets/90437591/42bce895-b28a-4ace-8435-9dae2422dc29)

_Figure 1: Error message when all fields are missing_

Figures 1 and 2 demonstrate what the user sees when they try to submit an uncompleted form.



![image](https://github.com/uvic-teach/project-m1-team12/assets/90437591/92f48c09-9198-4688-93ce-076e4b7eafa7)


_Figure 2: Error message when only Start Date & time field is missing_



In addition to sanity checking that all form fields exist before submitting, we have also implemented a check to make sure that the start date is before the end date before submitting an event. The following code block illustrates how this check is being performed in our Events Microservice code.


```
// Check if start date is after the end date
if (new Date(formattedStartDateTime) > new Date(formattedEndDateTime)) {
    setErrorMessage('Start date must be before end date');
    return;
}
```


The following image depicts the error message that is shown when the start date is after the end date selected.



![image](https://github.com/uvic-teach/project-m1-team12/assets/90437591/40580cb5-eb14-4d39-842f-819b9a9ef214)


_Figure 3: Error message when Start Date & Time is before End Date & Time_

Furthermore, a sanity check is also in place to make sure the start date and time is before the current date and time before submitting an event. The following code block illustrates how this check is performed.


```
// Check if start date is before the current date
if (new Date(formattedStartDateTime) < new Date()) {
    setErrorMessage('Start date & time must be after the current date & time');
    return;
}
```


Depicted in figure 4 is the form after a user clicks submit with the start date before the current date & time.



![image](https://github.com/uvic-teach/project-m1-team12/assets/90437591/928e38e1-cd1e-4860-ae70-b4992daeb860)


_Figure 4: Error message when Start Date & Time is before the current Date & Time_

## Test Plans

### Messaging Microservice

To test that the retry mechanism works, the following test plan has been devised:
| Test Scenario| Procedure | 
| --- | --- |
|Regular Operation | The client attempts to fetch the message history from the channel and receives the data |
|Retry Succeeds| The client attempts to fetch the message history from the channel and fails to receive the data. After a number of retries below the timeout threshold, the client successfully fetches the data from the channel. |
|Retry Fails | The client attempts to fetch the message history from the channel and fails to receive the data. After the maximum number of retries have occurred, the client stops requesting data and outputs an error message. |

### Resident Management Microservice

To test that the login API call work we created the following test plan:
| Test Scenario | User Behavior | System Response |
| --- | --- | --- |
| Empty Input field| User presses login without entering Information | User is prompted with the error message "Please make sure email and password are both filled in" |
| incorrect login information| User enters login information that is incorrect | User is prompted with the error message "Login Unsuccessful. Please make sure email and password are correct" |  
| correct user info | User enters their correct login information | User is redirected to the homepage of the website |  
  
To test that the Create user API call work we created the following test plan:
| Test Scenario | Incorrect Behavior | System Response |
| --- | --- | --- |
| empty input field | User tries to create a user without any information filled in | User is prompted with the error message "Please ensure all input fields are filled out" |
| reused username or email | user attempts to input a username or email that already exists and tries to resister user | User is prompted with the error message "Username or email already exist. please try again with a different username or email" |
| unique username and email | User inputs unique username, email, and password into the system | User is prompted with the message "New user created successfully" |

### Events Microservice

In order to test whether or not this quality attribute objective has been met, we created a list of all of the possible cases the form should not be submitted. Then we manually tested each of the scenarios below to make sure that the response to the incorrect behavior was as expected.


<table>
  <tr>
   <td><strong>Test Case Number</strong>
   </td>
   <td><strong>Incorrect Behavior</strong>
<p>
<em>Empty:</em> Not yet been filled/selected
<p>
<em>Filled:</em> Name or Date & Time details filled
   </td>
   <td><strong>Response to Incorrect Behavior</strong>
   </td>
  </tr>
  <tr>
   <td>1
   </td>
   <td>Event Name: <em>Empty</em>
<p>
Start Date & Time: <em>Empty</em>
<p>
End Date & Time: <em>Empty</em>
   </td>
   <td>User is prompted with the following error message: 
<p>
 \
“Please fill the following fields: event name, start date & time, end date & time.”
   </td>
  </tr>
  <tr>
   <td>2
   </td>
   <td>Event Name: <em>Filled</em>
<p>
Start Date & Time: <em>Empty</em>
<p>
End Date & Time: <em>Empty</em>
   </td>
   <td>User is prompted with the following error message: 
<p>
"Please fill the following fields: start date & time, end date & time.”
   </td>
  </tr>
  <tr>
   <td>3
   </td>
   <td>Event Name: <em>Empty</em>
<p>
Start Date & Time: <em>Filled</em>
<p>
End Date & Time: <em>Empty</em>
   </td>
   <td>User is prompted with the following error message: 
<p>
“Please fill the following fields: event name, end date & time.”
   </td>
  </tr>
  <tr>
   <td>4
   </td>
   <td>Event Name: <em>Empty</em>
<p>
Start Date & Time: <em>Empty</em>
<p>
End Date & Time: <em>Filled</em>
   </td>
   <td>User is prompted with the following error message: 
<p>
“Please fill the following fields: event name, start date & time.”
   </td>
  </tr>
  <tr>
   <td>5
   </td>
   <td>Event Name: <em>Filled</em>
<p>
Start Date & Time: <em>Filled</em>
<p>
End Date & Time: <em>Empty</em>
   </td>
   <td>User is prompted with the following error message: 
<p>
“Please fill the following fields: end date & time.”
   </td>
  </tr>
  <tr>
   <td>6
   </td>
   <td>Event Name: <em>Filled</em>
<p>
Start Date & Time: <em>Empty</em>
<p>
End Date & Time: <em>Filled</em>
   </td>
   <td>User is prompted with the following error message: 
<p>
“Please fill the following fields: start date & time.”
   </td>
  </tr>
  <tr>
   <td>7
   </td>
   <td>Event Name: <em>Empty</em>
<p>
Start Date & Time: <em>Filled</em>
<p>
End Date & Time: <em>Filled</em>
   </td>
   <td>User is prompted with the following error message: 
<p>
“Please fill the following fields: event name.”
   </td>
  </tr>
  <tr>
   <td>8
   </td>
   <td>Event Name: <em>Filled</em>
<p>
Start Date & Time: <em>Filled</em>
<p>
End Date & Time: <em>Filled</em>
   </td>
   <td>User is prompted with no error message.
   </td>
  </tr>
  <tr>
   <td>9
   </td>
   <td>Start Date & Time is after the End Date & Time
   </td>
   <td>User is prompted with the following error message: 
<p>
“Start date & time must be before end date & time”
   </td>
  </tr>
  <tr>
   <td>10
   </td>
   <td>Start Date & Time is before the current date & time
   </td>
   <td>User is prompted with the following error message: 
<p>
“Start date & time must be after the current date & time.”
   </td>
  </tr>
</table>


