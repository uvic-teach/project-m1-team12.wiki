# Messaging Microservice

## Resident Messaging Activity Diagram

![image](https://github.com/uvic-teach/project-m1-team12/assets/63079400/247558b6-8d48-4ebc-b53d-d4d5991527b1)


### Resident Messaging Textual Description

For Resident messaging, the activity diagram has three swimlanes, one for each actor in the activity. The token starts with Resident 1, who creates a channel with Resident two. This flow then passes the token to the channel which is created, and then splits the token with a fork, allowing both residents to connect to the newly created channel. Once it has acknowledgement that both residents are connected, a join occurs, generating a new outgoing token to facilitate messaging on that channel.
At this point, there is an implicit fork and the control token is available at both edges based on the situation. Here we consider each path:
* No messages are sent, resulting in the end of the activity
* A message is written and posted to the channel
Here, a merge occurs that handles the flows from later processes. There is a decision that polls for new messages, and when one is received it delivers a notification to the other actors in the activity. Based on these notifications, the main loop of the activity repeats.
Once no further messages are sent, the activity ends.

# Events Microservice

## Adding Events Activity Diagram

![image](https://github.com/uvic-teach/project-m1-team12/blob/98ca433a311f2534b287d71222c74c2b76019114/Milestone3/ActivityDiagrams/ActivityDiagramEventsMicroservice.png)


### Adding Events Textual Description

