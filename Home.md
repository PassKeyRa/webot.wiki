# Welcome to the WeBot wiki!

## Development plan

### Business Goals and Objectives

- We will make paid software without ads.
- We plan to make this app available with paid subscriptions.
- We plan to make this app widely used around the world (with help of ads).
- We will make deploying infrastructure as simple as possible.
- We plan to expand the capabilities of the application over time.

### Roles and responsibilities

| Stakeholder's Name | Roles             | Responsibilities                        |
| ------------------ | ----------------- | --------------------------------------- |
| Developer          | Backend engineer  | Telegram bot development                |
|                    | Backend engineer  | Backend development                     |
|                    | DevOps engineer   | Deployment                              |
|                    | Frontend engineer | Frontend development                    |
|                    | QA                | Requirement analysis                    |
| Manager            | Product manager   | Create plan                             |
|                    | Product owner     | Determine user stories                  |
|                    | Product owner     | Determine business goals and objectives |

### Project Glossary

- Backend - Part of code that is not visible to end user
- Frontend - Part of code with which end user directly interacts
- Unit test - a piece of code that checks whether another piece of code works as expected
- Admin - a user that has “admin” role in telegram chat
- DevOps - assistance in integrating development and operation
- QA - quality assurance of code and infrastructure
- Chat update - receiving a new message and adding it to the database
- Bot - an automated tool that is added to the telegram chat and publishes a link to the web interface with messages from the chat

### Requirement Analysis and Specifications

#### Features

| ID  | User Story Title  | Priority |
| --- | ----------------- | -------- |
| 1   | Chat publication  | Must     |
| 2   | Web chat reading  | Must     |
| 3   | Access control    | Normal   |
| 4   | Admin rights      | Normal   |
| 5   | Chat updates      | Low      |
| 6   | Media processing  | Low      |
| 7   | Publishing rights | Low      |

#### User Stories

| Status        | User Type    | User Story Title  | User Stories                                                                               |
| ------------- | ------------ | ----------------- | ------------------------------------------------------------------------------------------ |
| **Done**      | Chat Admin   | Chat publication  | As a chat admin I want to publish my chat in the internet with telegram bot                |
| **Done**      |              | Access control    | As a chat admin I want to be the only want who can publish the chat                        |
| `TODO`        |              | Admin rights      | As a chat admin I want to be able to revoke access to chat in web                          |
| `TODO`        | Chat User    | Chat updates      | As a user I want the chat to update automatically                                          |
| `TODO`        |              | Media processing  | As a user I want to see not only text messages but also assets such as videos and pictures |
| _In progress_ |              | Web chat reading  | As a user I want to read chat messages from published chat in web browser                  |
| `TODO`        | Legal Lawyer | Publishing rights | As a copywriter I want to be able to complain about the materials in published chats       |

### Quality Attributes

| Characteristics        | Sub-Characteristics Definition | How we will achieve it                                                                                                                  |
| ---------------------- | ------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------- |
| Usability              | User interface aesthetics      | Client will use Telegram app user interface to communicate with our bot                                                                 |
| Reliability            | Recoverability                 | Bot should be able to recover in case of crash or failure automatically (automatic restart)                                             |
| Reliability            | Fault tolerance                | At least some nodes of bot should be available at any time (replication)                                                                |
| Security               | Confidentiality                | The published chat history is available for viewing by users who followed the link                                                      |
| Performance Efficiency | Time-behavior                  | Maximum load time should not be bigger than 5 s. To achieve this we need to test load speeds of the app and optimize the code if needed |

### Constraints

- Do not store more than 5000 messages per chat
- The bot should not read chats for which it does not have permission
- The bot should not publish chats unless an admin asked him to do it
- The bot should not publish chats if admin haven’t paid for the subscription

### Architecture

[Link to the board](https://miro.com/app/board/o9J_lzxVDsw=)

### Prototype Screenshots

![1](https://i.ibb.co/1sMw7wT/screen01.jpg)
![2](https://i.ibb.co/Tbv0j0K/screen02.jpg)

### Software Development Plan

| Status        | **Inception Phase**    |                         |                    |                                                                                                                                   |                                                                                                                                        |
| ------------- | ---------------------- | ----------------------- | ------------------ | --------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
|               | # Iteration            | Timeline                | Stakeholder        | Activities                                                                                                                        | Artifacts                                                                                                                              |
| **Done**      | 1                      | 25/08/2021 - 26/08/2021 | Manager            | Determine Business goals and objectives with valid justification, Identify the stakeholders, Establish roles and responsibilities | Deliver the documentation of achieved milestones                                                                                       |
| **Done**      | 2                      | 25/08/2021 - 26/08/2021 | Developer          | Requirement engineering (20% user stories)                                                                                        | Update the documentation of achieved milestones with User stories                                                                      |
|               | **Elaboration Phase**  |                         |                    |                                                                                                                                   |                                                                                                                                        |
|               | # Iteration            | Timeline                | Stakeholder        | Activities                                                                                                                        | Artifacts                                                                                                                              |
| **Done**      | 1                      | 25/08/2021 - 26/08/2021 | Manager            | Revise User Stories (100%)                                                                                                        | Document 100% user stories                                                                                                             |
| **Done**      | 2                      | 25/08/2021 - 26/08/2021 | Developer, Manager | Software development planning                                                                                                     | Iteration Plan                                                                                                                         |
| **Done**      | 3                      | 25/08/2021 - 26/08/2021 | Developer          | Software Architecture, Test Plan                                                                                                  | Software architecture document, Test Plan Document                                                                                     |
| **Done**      | 4                      | 25/08/2021 - 26/08/2021 | Developer, Manager | Transition plan                                                                                                                   | Transition plan document                                                                                                               |
|               | **Construction Phase** |                         |                    |                                                                                                                                   |                                                                                                                                        |
|               | # Iteration            | Timeline                | Stakeholder        | Activities                                                                                                                        | Artifacts                                                                                                                              |
| **Done**      | 1                      | 30/08/2021 - 12/09/2021 | Developer          | Implement Chat publication, Unit test cases                                                                                       | Telegram chat bot, Unit test results                                                                                                   |
| **Done**      | 1                      | 30/08/2021 - 12/09/2021 | Developer          | Implement Web chat reading, Unit test cases                                                                                       | Simple web page with text messages from the chat, Unit test results for backend                                                        |
| **Done**      | 1                      | 30/08/2021 - 12/09/2021 | Developer          | Implement Access control, Unit test cases                                                                                         | Working feature 1 branch, Unit test results                                                                                            |
| **Done**      | 2                      | 13/09/2021 - 26/09/2021 | Developer          | Implement Admin rights, Unit test cases                                                                                           | Error page, Unit test results                                                                                                          |
| _In progress_ | 2                      | 13/09/2021 - 26/09/2021 | Developer          | Implement Chat updates, Unit test cases                                                                                           | Refreshable page, Unit test results                                                                                                    |
| `TODO`        | 3                      | 27/09/2021 - 03/10/2021 | Developer          | Implement Media processing                                                                                                        | Web page with integrated media viewer                                                                                                  |
| `TODO`        | 3                      | 27/09/2021 - 03/10/2021 | Developer          | Implement Publishing rights                                                                                                       | Documentation of complaint procedure "Fill complaint report" button                                                                    |
|               | **Transition Phase**   |                         |                    |                                                                                                                                   |                                                                                                                                        |
|               | # Iteration            | Timeline                | Stakeholder        | Activities                                                                                                                        | Artifacts                                                                                                                              |
| `TODO`        | 1                      | 25/09/2021 - 06/10/2021 | Developer          | Integration, end to end testing, training for Users and Developers                                                                | Github repository, merged branches, integration and ended to end test results, final README for developers and Users, deployed product |
| `TODO`        | 2                      | 01/10/2021 - 06/10/2021 | Developer, Manager | Final product release                                                                                                             | Working Product                                                                                                                        |

### Milestones

| Milestone | Timeline                | Status        |
| --------- | ----------------------- | ------------- |
| Alpha     | 31/08/2021 - 06/09/2021 | **Done**      |
| Beta      | 18/09/2021 - 25/09/2021 | **Done**      |
| Gamma     | 04/10/2021 - 09/10/2021 | _In progress_ |