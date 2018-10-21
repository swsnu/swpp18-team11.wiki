# Design and Planning Document
# 20/10/2018 version 1.0
일단 예시에 나온 목차 그대로 옮겨왔습니다
저희 플젝에 맞게 적당히 수정하면서 채워나가면 되겠죠
## System Architecture
### Model
(picture)
### View
(picture)
### Controller
(picture)
***
## Design Details
　|Design
----|------
8|Are all parts of the document in agreement with the product requirements?
10|Is the architecture of the system described, with the major components and their interfaces?
10|Are all the external interfaces to the system specified in detail?
10|Are the major internal interfaces (e.g., client-server) specified in detail?
8|Is there sufficient detail in the design to start Iteration 1?
4|Is there reasonable detail in the design for features in future iterations?
### Frontend Design
(overall picture)
### Frontend Algorithms
#### Components
#### Subcomponents

#### Services

### Frontend Relations
(picture)
### Backend Design
***
## Implementation Plan
　|Planning
----|------
8|Is the plan for Iteration 1 sufficiently complete to start the implementation ?
4|Are the subteams identified and has enough thought been given to parallelization of effort and team dependencies?
4|Is there a discussion of the risks associated with this plan?
4|Are the testing activities scheduled at the appropriate times?

 Our implementation plan is to make visible outcome every sprints, following agile process.
We are going to make basic code to run the simplest user story at the first sprint, and as we progress into further sprints, we are going to write diversive, expanded user stories, and implements additional features to fulfill the user stories.

 Basic features to implement are Select Food, Specify Order, Select Options, My Cart, Payment, Manage Orders.
It is based on our basic user story that a customer visits a store and uses a device placed on the store.
We are going to make basic implemantation about these in sprint 2, and make unit test codes at sprint 3. Implementations at further sprints will be tested at the applicable sprint.

 There is no risk of missing key features at the final demo because it will be implemented at the first sprint.
Every sprint will have upgraded version of our product, so we can introduce our product with working demo at the end of the every sprint.

Page          |Feature         |Difficulties|Time(Days)|Sprints|Assignee|Challenge
--------------|----------------|------------|----|---|---|--|
Select Food   |Display categories and menus|1|1|2|유지호
Specify Order |Adjust quantity of the menu|1|1|2|이경근
Select Options|Customize options of the menu|0.5|0.5|2|이경근
My Cart	      |Check and edit my cart|1.5|1.5|2|유지호
Payment	      |Payments, send information to manage orders page|1.5|1|2,3|이경근
Manage Orders |Manage orders, inform customers|2|1.5|2|김알찬
Sign in	      |Sign in with user account|1|1|4|-|
Sign up       |Make new account|1|1|4|-|
Select Store  |Choose a store based on location|3|3+|3|-|Geo Query API, Google Map Integration
My Order      |Check my order’s status|1|1|4|-|

***
## Testing Plan
　|Testing
----|------
5|Does the design take into account testability of the various units, components, and subsystems ?
4|Is there a discussion of how unit testing will be done?
6|Is there a discussion of how functional (API) testing will be done automatically?
4|Is there a discussion of how acceptance/integration testing will be done?
### Unit Testing
### Functional Testing
### Acceptance & Integration TestingDocument
***
　|Clarity
----|------
4|Is the solution at a fairly consistent and appropriate level of detail?
4|Is the solution clear enough to be turned over to an independent group for implementation and still be understood?
5|Is the document making good use of semi-formal notation (UML, diagrams, etc)
4|Is the document identifying common architectural or design patterns, where appropriate?
4|Is the document carefully written, without typos and grammatical errors?
## Revision History