# Software Architecture Document

View our Software Architecture Document [here](https://github.com/uvic-teach/project-m1-team12/wiki/Software-Architecture-Document).

# EasyLife Demo

View our video outlining all of the features of the EasyLife system we have developed [here](https://drive.google.com/file/d/1GMXvV-GcPdFtvvTpmraUwn6svUBg_WXD/view?usp=sharing)

# EasyLife Architecture Review

## 1. Purpose of Review

To ensure that the implementation and design of the EasyLife system is fit for purpose, the design and architectural decisions will be reviewed. This review will focus on the ability of the architecture to be introduced to a new developer in a maintenance role.


## 2. Subject

The subject of this review will be the microservice structure of the EasyLife system. Each of its three components have a question set to gain insights on their design and fitness. These questions will focus on what maintainers need to know which is the idea behind the system, what modules do what, the interfaces and dependencies, as well as the constraints of the system.


## 3. Question Sets and Analysis


### 3.1 Messaging Microservice

**Question Set Name**: Messaging Microservice Maintainter Onboarding

**Purpose**: 

To ensure that the structure and architectural decisions of the messaging microservice are fit for maintenance for a new developer.

**Stakeholders:**

All senior developers and new developers.

**Questions**:

1. What tactic would you use for recovering from a fault? 

2. Does the level of detail of the Resident Messaging Activity Diagram provide enough clarity on its operation?

3. What strategies have been put in place to ensure availability in the event of a failed deployment?

**Responses:**

1. Ping/Echo was used to ensure that the system was operating correctly, and if the system detected a fault, a developer would need to go and manually fix the issue

2. Yes this diagram provided enough clarity, but it should be expanded to include loops for more messages and branches for Resident 2 to send messages.

3. Rollback was used to ensure that a working version of the system could be available at all times. The entire project was dockerized, so that in the event of a deployment that was unsuccessful, the most recent successful deployment could be used.

**Reflection:**

1. Based on the results of this architecture review, it was concluded that in addition to the recovery availability tactic already used by the Messaging Microservice, a detection tactic such as ping/echo or heartbeat could be used to help determine if the service goes down. The current architecture allows for a clear path to recovering from issues, but we had not taken into account detection of an issue in the first place. By adding this new availability tactic, we can ensure the uptime of the service.

2. It was also determined during the review that for onboarding new developers in a Maintainer role, the activity diagrams could be expanded to include more loops and branches for responses from a resident during the messaging process. These diagrams were created specifically to show the initialization of a message thread, so the omission of the other paths is not an error with the original document. However, adding these other data flows would be helpful to illustrate the alternatives and make the entire view more robust, especially when explaining the use case to new developers.

3. Implementing a single docker container or CI flow that hosts all 3 microservices and our front end would be technically challenging, however it would allow us to automatically revert to a working version of our system without having to do any manual recovery or decision making. Currently we have no tactics in place specifically for issues deploying updates, and no other tactic beyond the retry mechanism for recovery. By implementing a form of containerization, we could achieve a wider range of availability options across multiple scenarios, including at deployment time and at runtime.


### 3.2 Resident Management Microservice

**Question Set Name**: Resident Management Microservice Maintainter Onboarding

**Purpose**: 

Ensuring the resident management microservice is well suited for a new developer maintaining the system.

**Stakeholders:**

New and senior developers on the team.

**Questions**:

1. To keep critical systems available, what tactics would you use?

2. What are the best strategies to use to ensure all users of a system behave differently when the state of a user changes?

3. What tools and methods would you use to easily upgrade your system in the event of a change such as new features or components?

**Responses:**

1. A Removal from service of approach is used by the other team to ensure availability by including a load balancer in front of all of their services. They can tell which microservices are alive and which ones can be targeted. It will not send anymore requests until load decreases.

2. Manager class was used by the other team in their project. They instantiate classes to respond to a change of state.

3. Automated deployments and continuous integration are being used to ensure their services are responsive to change. If all tests are passing then they can deploy which allows for a quick response in the event of changes.

**Reflection:**

1. In the resident management microservice, we currently use exception handling to ensure that users are constantly able to stay active on our system. During our review, we found that other teams recommend using a load balancer to see which services are alive, and which ones can be targeted. They use the load balancer to make sure no new request gets sent until the load decreases. In future iterations of our project, we could use a load balancer along with exception handling to ensure the availability of our service is high. This would change a lot of our current configurations, however it could improve the availability of our system if implemented.

2. When managing state change, we currently check what type of user is using our system and react accordingly using different instances. The idea that the other team had was similar to our current method in which they use a manager class to support entities of similar types. This strategy combined with ours would not be too challenging to complete as they are very similar Ideas, and using them will help our microservice manage state in an efficient way.

3. We are currently using manual deployments to deploy our code when a new version is ready for release. This process is timely and requires all of us to approve the new changes and test each microservice individually. This allows us to make sure everything is in working order before we deploy, however it is a timely process. Having integration and unit tests built into our version control system, as well as setting up an automatic deployment pipeline like the other team suggested would be very useful for us to implement as it would make our system more resilient to changes, and creates faster upgrades.


### 3.3 Events Microservice

**Question Set Name**: Events Microservice Maintainter Onboarding

**Purpose**: 

Provide clarity and details about the Events microservice to onboard new developers to maintain the system and implement new features.

**Stakeholders:**

All senior developers and new developers as well as any other stakeholders that use the system such as administrators, residents, nurses, cooks, etc.

**Questions**:

1. What strategies and technologies are implemented in your system, to ensure scalability and maintain performance during peak loads?

2. What mechanisms are in place to ensure data consistency and integrity, especially when entities/objects are created, modified, and/or removed?

3. What are the key interfaces used to ensure seamless cohesion with other microservices?

**Responses:**

1. We are using docker containers for hosting our microservices, and so it is possible that in times of high load, further containers can be spun up to manage/handle the increased traffic. Since we are being hosted by Cloudflare, they will dynamically cache the site for regions with high traffic, reducing load on our server.

2. In our queue singleton, we are using mutexes to ensure multiple reads/writes do not occur at the same time for one triage queue. This results in a higher consistency and integrity in our queue data, and less of a probability of race conditions occurring.

3. We have a user structure that contains the user information (e.g. ID, name, PHN, etc.), which is copied across all microservices. Besides that, we have utilised standardised RESTful interfaces for querying the microservices. By using basic HTTP POST/GET requests, we are able to maximise compatibility across all microservices, no matter their design or language (in our case, we are using Python, TypeScript, and Golang in our three microservices, and so using RESTful interfaces allows us to interact seamlessly)

**Reflection:**

1. Through these questions, we learned that in order to create a scalable and maintainable system during peak loads, the other team is using docker containers to host each of the microservices. This makes it possible to manage times of high loads, as containers can be built and run to manage increased traffic. Another technology that has been implemented as part of the other system that helps with performance is hosting the microservice on Cloudflare. Cloudflare dynamically caches sites for regions with high traffic which reduces the loads on servers. The Events Microservice ensures scalable and maintainable performance during peak loads by using asynchronous database calls. The microservice is hosted on fly.io and uses a Supabase database. In hindsight, it could be really valuable to set up docker containers for the microservice, as not only would it provide better performance, but the containers would make development on different machines with different people very efficient. Furthermore, we did not know that Cloudflare could dynamically cache sites where there is high traffic. Deploying the Events Microservice on Cloudflare could significantly help with these peak loads.

2. The other team had a different approach to managing data consistency and integrity. They had a singleton queue with mutexes to ensure that multiple reads and writes do not occur at the same time to the same data entity. This resulted in them having a higher consistency and integrity of data as it decreased the probability of race conditions. Currently, in the Events Microservice, events can only be added or removed by the administrator. Currently, the only administrator in charge of adding events are the developers of the events Microservice. However, in the future, when there are multiple administrators creating and removing events, it could be very valuable to include mutexes in the code to avoid race conditions.

3. The key interfaces that the other team uses to interact with other microservices are the User structure, and standardised RESTful interfaces. The user structure contains the user information such as name, birthdate, and more. This structure is copied across all other microservices. Besides that, they use standardised RESTful interfaces to query microservices, just as we do with all of our microservices. Basic HTTP, POST,GET,DELETE, and other requests are used to to maximise compatibility across all microservices, no matter the design or language.