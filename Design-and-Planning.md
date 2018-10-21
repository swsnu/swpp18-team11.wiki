# Design and Planning Document
# 20/10/2018 version 1.0
일단 예시에 나온 목차 그대로 옮겨왔습니다
저희 플젝에 맞게 적당히 수정하면서 채워나가면 되겠죠
## System Architecture
![](https://svgshare.com/i/8ui.svg)

The above architecture is the bird-eye view of the entire system. It comprises two main components: backend and frontend, each of which component has three components: model, service, views(components). (Frontend models are not shown above because they are thin wrappers only used for type checking).

Deployment components like database, cache, and servers are included as well.


### Model
This is django-specific model diagram. Actually, since only models we deal with in development are Django ORM ones, we described it in class-like diagram rather than relational UML. Note that the representation (A -o B) means A to B is one to many relationship and (A o-o B) means A to B is many to many relationship.
![](https://i.imgur.com/nichxuZ.png)


### View

### Service

### Deployment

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
### Frontend Components
#### Components
1. select-food
   * getCategories()
      * fetch product category from my-cart service
   * getMyCartCount()
      * fetch the number of products in my-cart from my-cart service
   * selectCategory()
      * expand the selected category
   * emptyCart()
      * remove all products from my-cart
2. specify-order
   * getProductInfo()
      * fetch product information (e.g. id, base_price, etc.)
   * openOptionSelectPage()
      * expand "select option" tab
   * updateTotalPrice()
      * update total price interactively when user changes order specification
   * updateOptionChange()
      * update selected option interactively when user changes option specification
   * increment(), decrement()
      * increment or decrement product quantity
   * cancel()
      * cancel specifying order and navigate back to the previous page 
   * addToCart()
      * add current order specification to my-cart
   * buyNow()
      * navigate to "payment" page and pay for the specified order (and products in my-cart if any) 
3. select-option
   * getOptionByID()
      * return which option is being modified. called inside the increment() and decrement() method
   * increment(), decrement()
      * increment or decrement option quantity and emit the event to spcify-order component
   * cancel()
      * cancel specifying option and close the "select option" tab
   * confirm()
      * confirm option change and close the "select option" tab
4. my-cart
   * updateMyCart()
      * ?
   * getMyCart()
      * fetch products enlisted in my-cart. called in ngOnInit()
   * updateTotalPrice()
      * update total price of my-cart. called in ngOnInit()
   * selectIndex()
      * return the index of the selected product in the my-cart list
   * hasOptions()
      * returns whether the selected product has selected options
   * increment(), decrement()
      * increment or decrement product quantity
   * updateOptionsChange()
      * update option change
   * removePurchasable()
      * remove selected product from my-cart
   * emptyCart()
      * remove all products from my-cart
   * back()
      * navigate to the previous page
   * sendToOrderPage()
      * navigate to the "select food" page
   * updatePurchasablePrice()
      * update price of selected product 
5. payment
   * getMyCart()
      * fetch products enlisted in my-cart. called in ngOnInit()
   * cleanUp()
      * clean up after payment is finished(i.e. empty my-cart, reset payment progress status). called in finishPayment() method
   * cancel()
      * ?
   * cancelPayment()
      * cancel specifying order and navigate back to the previous page
   * confirm()
      * progress to the next payment stage (confirm buylist -> choose payment method -> do pay)
   * confirmBuyList()
      * change payment progress status from "confirm buylist" to "choose payment method"
   * confirmPaymentMethod()
      * change payment progress status from "choose payment method" to "do pay"
   * setPaymentMethod()
      * set chosen payment method
   * finishPayment()
      * notify the payment info to "manage-order" component, clean up, and navigate to "select food" page
6. manage-order
   * handleNotDoneClick()
      * change ticket state to doing
   * handleDoneClick()
      * ? refresh ticket state
   * handleMoveToDoing()
      * change ticket state to doing
   * handleDelete()
      * delete ticket
   * handleMoveToDone()
      * change ticket state to done
7. manage-order-display ??
   * ngOnInit()
      * subscribe observables from manage-order-state service 

#### Services
1. menu-data
   * getCategories()
      * request product category data to backend 
   * handleError()
      * ?
2. my-cart
   * toMyCartPage()
      * navigate to "my cart" page
   * loadStorage()
      * load my-cart from local storage and return my-cart
   * saveStorage()
      * save my-cart in local starage 
   * getMyCartCount()
      * return the number of items in my-cart
   * getTotalPrice()
      * return the total price of my-cart
   * isEmpty()
      * return whether the cart is empty
   * removePurchasable()
      * remove product from my-cart
   * getMyCart()
      * ?identical to loadStorage()
   * setMyCart()
      * ?identical to saveStorage()
   * addMyCart()
      * add product to the my-cart
   * updateMyCart()
      * ?identical to saveStorage()
   * emptyMyCart()
      * remove all products from my-cart
3. payment 
   * toPaymentPage()
      * navigate to "payment" page
   * notifyPaymentFinished()
      * notify payment information to manage-order component
4. manage-order
   * list()
   * patchState()
      * update ticket state to db and return the updated ticket
   * deleteTicket()
      * delete ticket from db
   * loadTicket()
      * return new Ticket object
   * loadTicketPurchasable()
      * return new TicketPurchasable object, which will be contained in Ticket object
   * loadTicketPurchasableOption()
      * return new TicketPurchasableOption object, which will be contained in TicketPurchasable object
5. manage-order-state
   * forceRefresh()
   * diff()
6. tts
   * playTTS
### Frontend Relations
(picture)
### Backend Design
Below are api endpoints for our application:

| Model          | API                    | GET                                                            | POST                    | PUT | DELETE                      | PATCH               |
|----------------|------------------------|----------------------------------------------------------------|-------------------------|-----|-----------------------------|---------------------|
| User           | api/v1/sign_in         | x                                                              | Provide an access key   | x   | x                           | x                   |
|                | api/v1/sign_out        | x                                                              | Discard an access key   | x   | x                           | x                   |
| Franchise      |  api/v1/franchise      | Find franchise by name                                         | x                       | x   | x                           | x                   |
| Store          | api/v1/store           | Find nearby stores                                             | x                       | x   | x                           | x                   |
| Purchsable     | api/v1/purchasable     | Get menus of purchasables                                      | x                       | x   | x                           | x                   |
|                | api/v1/purchasable/:id | Get specific purchsable                                        | x                       | x   | x                           | x                   |
| Tx             | api/v1/tx              | Get a transaction info                                         | Build a new transaction | x   | x                           | x                   |
|                | api/v1/tx/:id/finish   | x                                                              | Finish a transaction    | x   | x                           | x                   |
| Ticket         | api/v1/ticket          | Get all tickets of my store                                    | x                       | x   | x                           | x                   |
|                | api/v1/ticket/:id      | Get specific ticket state                                      | x                       | x   | Delete a ticket (when done) | Change ticket state |
| Sound URL(TTS) | api/v1/order_tts       | Get a sound url for noticing a customer his/her order is ready | x                       | x   | x                           | x                   |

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

 Every members of the team will be in charge of each features below. We will make frontend models components, services and backend models required to build the feature, and share implemented properties with each other.

Page          |Feature         |Difficulties|Time(Days)|Sprints|Assignee|Challenge
--------------|----------------|------------|----|---|---|--|
Select Food   |Display categories and menus|1|1|2|유지호
Specify Order |Adjust quantity of the menu|1|1|2|이경근
Select Options|Customize options of the menu|1|0.5|2|이경근
My Cart	      |Check and edit my cart|1|1.5|2|유지호
Payment	      |Payments, send orders to clerk|1|1|2,3|이경근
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

Our codebase is divided into two ends: frontend, backend. For each unit, it is split into sublayers to be tested. In order to carry out unit-testing time efficiently, **mocks** and **stubs** are required to be installed in place of their dependencies.

In our design, backend server consists of three layers: models, services, and views. Model classes, which are all located in models/ directory, are tested with `sqlite3 memory db`. Services are glues between models and views. We will be utilizing `MagicMock` class and `patch` function from standard `unittest.mock` library. Likewise, Testing on views will be covered with similar manner. We chose `pytest` instead of python unittest module, because of clear syntax and easy fixture declaration.

Angular frontend codes comprise three layers: models, services, and components. Model class is merely thin wrapper of JSON object without significant functionalities. So Two layers remain to be tested. Service layers will be tested with useful tools from mock, spy and DI toolbox: `TestBed.configureTestingModule` , `spyOn`  function, and so on. Component testing will be done in similar way. We chose Jasmin and Karma as JS test framework.

We aim to keep coverage above 80% in any case.

### Functional Testing

All apis will be covered. Thanks to powerful support for api testing that `pytest-django` provides, api tests are done at ease. we will follow our simple use cases(choosing food, transaction, and ticket managements) for testing with model data mocked.

Both backend and frontend are going to be tested using `pytest`, `pytest-django`, `Karma` and `Jasmin`.

### Acceptance & Integration Testing

As we noted in *Requirement and Specification*, we will be using gherkin feature files as living behavior specifications. We will have the feature files tracked in git repository and will update it whenever requirements change. Also, we will use `cucumber` which compiles them to living acceptance testings automatically.

We use Travis CI for automatic continuous integration test without human intervention.

***
　|Clarity
----|------
4|Is the solution at a fairly consistent and appropriate level of detail?
4|Is the solution clear enough to be turned over to an independent group for implementation and still be understood?
5|Is the document making good use of semi-formal notation (UML, diagrams, etc)
4|Is the document identifying common architectural or design patterns, where appropriate?
4|Is the document carefully written, without typos and grammatical errors?
## Revision History