# Messaging Microservice

## Resident Messaging State Diagram

![image](https://github.com/uvic-teach/project-m1-team12/assets/63079400/5266ae31-c23f-4093-bc29-f4f5ea0ff86f)

### Resident Messaging Textual Description

For Resident messaging, the state diagram operates starting under the assumption that no open channel exists. When a channel is first created, we await a channel to be returned. Once a channel exists, the resident can write and publish a message. This occurs in its own composite state where new messages are polled for, and when an unpublished message is found, it writes it to the channel. The channel can remain open indefinitely, receiving and publishing messages from any connected residents. Once enough residents detach from the channel and only one remains, the channel then closes.