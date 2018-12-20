# Design and Planning Document
# 20/12/2018 version 2.0 (Final)

## System Architecture
![](https://svgshare.com/i/8ui.svg)

The above architecture is the bird-eye view of the entire system. It comprises two main components: backend and frontend, each of which component has three components: model, service, views(components). (Frontend models are not shown above because they are thin wrappers only used for type checking).

Deployment components like database, cache, and servers are included as well.


### Model
This is django-specific model diagram. Actually, since only models we deal with in development are Django ORM ones, we described it in class-like diagram rather than relational UML. Note that the representation (A -o B) means A to B is one to many relationship and (A o-o B) means A to B is many to many relationship.
![](https://i.imgur.com/nichxuZ.png)


### View
Brief view relationship is as following:
![](https://svgshare.com/i/8x1.svg)
This is view of customer side service(sign-in to store selection).  

1. Sign in page(/signin)
- Let a user sign in with his/her account.
- If the user clicks 'New account' button, navigate to page 9.

2. Sign up page(/signup)
- Let a user create a new account.
- If the user clicks 'Sign up' button, create a new account and navigate to page 8.

3. Store Selection page(/store)
- Display 'Google Map' of current user's location.
- Show icons of available stores around on the map.
- Show lists of available stores below the map.
- If the user clicks store list, navigate to page 1 of selected store.

4. My Order page(/myorder)
- Display my orders' store information, order number, priority.
- User can touch to expand the order's detail.

![](https://svgshare.com/i/8wJ.svg)
These views are main features of KiWi Order, from customizing orders to managing, displaying them.  

5. Select Food page(/order)
- Display categories and menus of selected category.
- If a user clicks the menu's picture, navigate to page 2.

6. Specify Order page(/order/{:id})
- Show selected menu's picture, name, quantity and price.
- The user can adjust quantity by clicking '+', '-' buttons.
- The user can check total price with given quantity and options.
- If the user clicks 'Option select' button, expand 'Select option' tab inside this page.
- If the user clicks 'Add to My Cart' button, add menu into my-cart and navigate back to page 1.
- If the user clicks 'back' button, navigate back to page 1.
- If the user clicks 'Buy Now' button, add menu into my-cart and navigate to page 4.

7. Select Option tab
- The user can adjust quantity of options by clicking '+', '-' buttons.
- If the user clicks 'cancel' button, discard options selected and close the tab.
- If the user clicks 'Confirm' button, add options to menu and close the tab.

8. My Cart page(/mycart)
- Display icons, name, selected options, price, adjust quantity button of each selected menus.
- If the user clicks 'Option Select' buttons, 'Select option' tab opens.
- User can check total price of selected menus.
- If the user clicks 'back' button, navigate back to page 1 or 2.
- If the user clicks 'empty' button, clear my-cart and navigate to page 1.
- If the user clicks 'Purchase' button, navigate to page 5.

9. Payment page(/payment)
- In 'Confirm' tab, display lists of the menus to purchase.
- In 'Payment method' tab, display methods of payments with checkbox.
- In 'Payment final' tab, show guides to make payment.
- If the user clicks 'cancel payment' button, clear my-cart and navigate to page 1.
- If the user makes the final payment, it sends order information to page 6 and navigate to page 1.

10. Manage Order page(/manage/order)
- Display orders' id number, menus, options for a clerk
- The clerk can change its status by clicking orders(Todo ↔ Doing)
- The clerk can drag and drop orders to 'Done' area to inform customers
- The clerk can drag and drop orders to 'Deleted' area to delete orders

11. Display Order page (/manage/display)
- Display orders id in 'Done' area and 'Todo/Doing' area.

### Service
Services are shown below:

![](https://3.bp.blogspot.com/-U1CRKKaqeiY/XBs5L3A7svI/AAAAAAAAAtY/5ajM7pa1B88_OCX6DtsoU0sBHKYH1F_OACLcBGAs/s1600/service.png)

Services are glues between models and views. As shown above, services not only connect between models, but they also imply domain logic that TxService requires both Tx model and Purchsable model to determine how much user should pay and which purchasable we need to bookkeep in a transaction. Similar roles applied to MyCartService and MyCart model. More details will be discussed in _Design Details_ section.

### Deployment

#### API Server
![](https://yuml.me/846ae968.png)

API Server is deployed with two components. One is UWSGI server which realizes django code to accept request and emit responses, and the other is nginx server which proxies the request it receives from user to uwsgi and relays the response emitted from uwsgi to the user.
This two stage components are battle-proven practice because container server(uwsgi) can only deal with requests on its own, while nginx can take other responsibilities such as static file serving, routing, virtual hosting, etc.

#### Caching Strategy
Both query and api results can be cached to handle large incoming traffic. Both caches in timely manner, where cache slots last for specific time range(e.g. 1 min, 1 hour) and then expire.

#### External Service
Only external service is Google TTS, which is free to use in the initial phase, but additional cost might be charged if we exceed the limit.

## Design Details
### Frontend Design
![](https://3.bp.blogspot.com/-DZ4Nz-hY6-o/XBs5LB-OZnI/AAAAAAAAAtM/gX8_9AOHMgYsT704WRl9_eVK1iwHjBZKwCLcBGAs/s1600/components.png)
![](https://1.bp.blogspot.com/-YSwpoascSy0/XBs5LCwbp7I/AAAAAAAAAtU/dIT4PUnTcBoXBKabaB0TwaAdFLJhH7pcQCLcBGAs/s1600/datatypes.png)

### Frontend Components
#### Components
1. select-food
   * getCategories()
      * fetch purchasable category
      * internal interface: **menu-data.service**
   * categorySelected()
      * expand selected category
2. specify-order
   * getpurchasableInfo()
      * fetch purchasable information (e.g. id, base_price, etc.)
      * internal interface: **menu-data.service**
   * openOptionSelectPage()
      * expand "select option" tab
      * internal interface: **select-option** 
   * updateTotalPrice()
      * update total price interactively when user changes order specification
   * updateOptionChange()
      * update selected option interactively when user changes option specification
      * internal interface: **select-option**
   * addToCart()
      * add current order specification to my-cart
      * internal interface: **my-cart.service**
   * cancel()
      * cancel specifying order and navigate back to the previous page 
   * buyNow()
      * add current purchasable to my-cart and navigate to "payment" page
      * internal interface: **my-cart.service**, **payment.service** 
3. select-option
   * displays options' quantity adjustment buttons
4. my-cart
   * getMyCart()
      * fetch purchasables enlisted in my-cart. called in ngOnInit()
      * internal interface: **my-cart.service**
   * getMyCartCount()
      * fetch numbers of items in my-cart.
      * if the cart is empty, navigate user to select-food page.
      * internal interface: **my-cart.service**
   * openOptionDialog()
      * open Option Dialog to adjust options' quantity
   * updateTotalPrice()
      * update total price of my-cart. called in ngOnInit()
      * internal interface: **my-cart.service**
   * increment(), decrement()
      * increment or decrement purchasable quantity
      * internal interface: **my-cart.service**
   * removeMyCartItem()
      * remove selected purchasable from my-cart
      * internal interface: **my-cart.service**
   * emptyCart() 
      * remove all my-cart items from my-cart
      * internal interface: **my-cart.service**
   * sendToOrderPage()
      * navigate to the "select food" page
   * back()
      * navigate to the previous page
5. payment
   * getMyCart()
      * fetch purchasables enlisted in my-cart. called in ngOnInit()
      * internal interface: **my-cart.service**
   * cleanUp()
      * clean up after payment is finished(i.e. empty my-cart, reset payment progress status). called in finishPayment() method
      * internal interface: **my-cart.service**
   * cancelStage()
      * go back to the previous stage (confirm buylist <- choose payment method <- do pay)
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
      * store the payment info(Ticket) into db, clean up, and navigate to "select food" page
      * internal interface: **payment.service**
6. manage-order
   * handleNotDoneClick()
      * change ticket state to doing
      * internal interface: **manage-order.service**, **manage-order-state.service**
   * handleDoneClick()
      * refresh ticket state
      * internal interface: **manage-order.service**, **manage-order-state.service**
   * handleMoveToDoing()
      * change ticket state to doing
      * internal interface: **manage-order.service**, **manage-order-state.service**
   * handleDelete()
      * delete ticket
      * internal interface: **manage-order.service**, **manage-order-state.service**
   * handleMoveToDone()
      * change ticket state to done
      * internal interface: **manage-order.service**, **manage-order-state.service**
7. manage-order-display
   * ngOnInit()
      * subscribe observables to render tickets and play tts notification
      * internal interface: **manage-order-state.service**, **tts.service**
   * ngOnDestroy() 
      * unsubscribe observables
8. sign-in
   * ngOnInit()
      * initializes initial 'username, password' value to take clean input
   * onClickSignIn()
      * try sign-in with given username and password
      * internal interface: **user.service**
   * onClickSignOut()
      * sign-out
      * internal interface: **user.service**
9. sign-up
   * ngOnInit()
      * initializes initial 'username, password, confirmPassword' value to take clean input
   * onClickSignUp()
      * try sign-in with given username, password, and confirmPassword
      * internal interface: **user.service**
10. select-store
   * ngOnInit()
      * initialize two child components - select-store-map, select-store-franchise
   * handleSelect()
      * set current franchise id from select-store-franchise and hand it to select-store-map
11. select-store-franchise
   * ngOnInit()
      * subscribe lists of franchise available with given keyword input
      * internal interface: **store.service**
   * toFranchiseOption()
      * convert fetch franchise data into franchise with given keyword
   * handleSelect()
      * pass selected franchise id to select-store component
12. select-store-map
   * ngOnInit()
      * fetch latitude and longitude and update markers around given lat, lng
      * internal interface: **geolocation.service**
   * ngOnChanges()
      * update markers
   * handleCenterchange()
      * update latitude and longitude, and so update markers
   * handleBoundsChange()
      * update radius and so update markers
   * updateMarkers()
      * searches stores around give latitude and longitude, within given radius
      * set markers of the found stores
      * internal interface: **store.service**

#### Services
1. menu-data
   * getCategories()
      * request purchasable category data to backend 
   * getProductInfo()
      * request purchasable detail data to backend 
2. my-cart
   * toMyCartPage()
      * navigate to "my cart" page
   * getMyCart()
      * request lists of my cart items of currently logged in user
   * getTotalPrice()
      * return the total price of my-cart
   * patchMyCartQty()
      * request patch of my cart item quantity with given quantity number
   * patchMyCartOptions()
      * request patch of my cart item options with given option lists
   * removeMyCartItem()
      * remove an item from my-cart
   * emptyMyCart()
      * remove all items from my-cart
3. payment 
   * toPaymentPage()
      * navigate to "payment" page
   * addTicket()
      * create and add a new ticket into db
4. manage-order
   * list()
      * fetch tickets from db, sorted by update time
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
      * propagate updated tickets observable
   * diff()
      * return difference between old tickets and new tickets (for internal use)
6. tts
   * playTTS()
      * requests tts voice to backend and play it
      * external interface: **gTTS**(external library)
7. user
   * signUp()
      * requests to post new user to backend with given username and password
   * signIn()
      * requests to try sign-in with given username and password
   * signOut()
      * requests to sign-out
   * setCurrentUser()
      * store currently signed in user in localstorage
   * getCurrentUser()
      * get currently signed in user
   * setCurrentStore()
      * requests to post store information which user is currently in
   * getCurrentStore()
      * requests to get store information which user is currently in
   * isLoggedIn()
      * return whether the user is logged in or not
   * getMyTx()
      * requests transaction information of the user to backend
8. store
   * searchFranchise
      * requests to get franchise of given keyword
   * searchStoresNearBy
      * requests to get lists of stores of given latitude, longitude, radius

### Frontend Relations
![](https://2.bp.blogspot.com/-IykO-p9kWRE/XBs5LMBDaeI/AAAAAAAAAtQ/KrcHE2QT0Q0ExMIPBLt3hhsRCH4f2yLmACLcBGAs/s1600/relations.png)
![](https://3.bp.blogspot.com/-fkfWhLE4vew/XBs6aJKcQMI/AAAAAAAAAtw/ydusnEiMRVwxyeWvvD8DneLV2u7UwDMjQCLcBGAs/s1600/relations1.png)
![](https://1.bp.blogspot.com/-YXeXzbiXtZA/XBs6aMKb1eI/AAAAAAAAAts/CBiaQmEkSAA1VjeaAUy-5V9SPdNo3D1NACLcBGAs/s1600/relations%2B2.png)
(halven picture)
   * Dotted lines stand for navigation
   * Solid lines stand for component-service dependencies

### Backend Design
Below are api endpoints for our application:

| Model          | API                    | GET                                                            | POST                    | PUT | DELETE                      | PATCH               |
|----------------|------------------------|----------------------------------------------------------------|-------------------------|-----|-----------------------------|---------------------|
| User           | api/v1/sign_in         | x                                                              | Provide an access key   | x   | x                           | x                   |
|                | api/v1/sign_out        | x                                                              | Discard an access key   | x   | x                           | x                   |
| Franchise      | api/v1/franchise       | Find franchise by name                                         | x                       | x   | x                           | x                   |
| Store          | api/v1/store           | Find nearby stores                                             | x                       | x   | x                           | x                   |
| Purchsable     | api/v1/purchasable     | Get menus of purchasables                                      | x                       | x   | x                           | x                   |
|                | api/v1/purchasable/:id | Get specific purchsable                                        | x                       | x   | x                           | x                   |
| Tx             | api/v1/tx              | Get a transaction info                                         | Build a new transaction | x   | x                           | x                   |
|                | api/v1/tx/:id/finish   | x                                                              | Finish a transaction    | x   | x                           | x                   |
| Ticket         | api/v1/ticket          | Get all tickets of my store                                    | x                       | x   | x                           | x                   |
|                | api/v1/ticket/:id      | Get specific ticket state                                      | x                       | x   | Delete a ticket (when done) | Change ticket state |
| Sound URL(TTS) | api/v1/order_tts       | Get a sound url for noticing a customer his/her order is ready | x                       | x   | x                           | x                   |

## Implementation Plan

 Our implementation plan is to make visible outcome every sprints, following agile process.
We are going to make basic code to run the simplest user story at the first sprint, and as we progress into further sprints, we are going to write diversive, expanded user stories, and implements additional features to fulfill the user stories.

 Basic features to implement are Select Food, Specify Order, Select Options, My Cart, Payment, Manage Orders.
It is based on our basic user story that a customer visits a store and uses a device placed on the store.
We are going to make basic implementation about these in sprint 2, and make unit test codes at sprint 3. Implementations at further sprints will be tested at the applicable sprint.

 There is no risk of missing key features at the final demo because it will be implemented at the first sprint.
Every sprint will have incrementally upgraded version of our product, so we can introduce our product with working demo at the end of the every sprint.

 Every members of the team will be in charge of each features below. We will make frontend models components, services and backend models required to build the feature, and share implemented properties with each other.

Page          |Feature         |Difficulties|Time(Days)|Sprints|Assignee|Challenge|
--------------|----------------|------------|----|---|---|--|
Select Food   |Display categories and menus |1|1|2|유지호|
Specify Order |Adjust quantity of the menu  |1|1|2|이경근|
Select Options|Customize options of the menu|1|0.5|2|이경근|
My Cart	      |Check and edit my cart       |1|1.5|2|유지호|
Payment	      |Payments, send orders to clerk|1|1|2,3|이경근|
Manage Orders |Manage orders, inform customers|2|1.5|2|김알찬|
Select Store  |Choose a store based on location|3|3+|3|김알찬|Geo Query API, Google Map Integration|
My Order      |Check my order’s status      |1|1|4|3|이경근|
Sign in	      |Sign in with user account    |2|1|4|이경근| |
Badge         |Display 'best. sale' badges  |1.5|2|4|이경근| |          
Sign up       |Make new account             |2|1|4|김알찬| |
CSS           |Make things shiny            |1|3|3-6|유지호|Responsive View|



***
## Testing Plan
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
## Revision History
* Rev. 1.00. 2018-10-22
   * initial version
* Rev. 2.00. 2018-12-20
   * System Architecture: updated Service picture (add MyCartService)
   * Design Details: updated frontend and backend design details with added features
   * Implementation Plans: updated