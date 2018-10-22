# KiWi order requirement and specification document
# 05/10/2018 version 1.0 

## Project Abstract
  ***KiWi Order*** is a flexible automatic ordering system for food stores such as coffee shops or restaurants. By integrating automatic kiosk and remote ordering service(e.g. using smart phones), ***KiWi Order*** will provide store managers with an easier, accessible solution for managing both customers who order at the store and those who order with their smart phones.

***

## Customer
  In general, any kind of food store managers can be our potential customers. More specifically, our main target customers will be managers of food store with high ordering traffics(e.g. low-priced coffee shops, college cafeterias, etc.)

***

## Competitive Landscape 
  Our main competitor is *CI Tech*, the manufacturer of the currently dominant unmanned kiosk products for food stores. We expect ***KiWi Order*** to be more competitive with respect to the following:
### 1. Price  
  Instead of machines which cost about $3,000 each, an iPad is decent enough for servicing ***KiWi Order***, costing only about $500(latest model of iPad 9.7). Moreover, the software updates will be 100% free, since ***KiWi Order*** is SaaS.
### 2. Flexibility  
  Unlike the existing kiosk systems which only provides kiosk service, ***KiWi Order*** also provides remote ordering service in a single system. With ***KiWi Order***, managers will no more have to worry about integrating the two.

***

## User Stories
We will be using the *Gherkin* feature files as acceptance tests, which act as living behavioral specifications.
### Feature 1
* Title: Select food
* Actors: Customer
* Scenario  
  1. An **iPad** is initially displaying food **categories**(e.g. hamburgers, beverages, snacks, etc.).  
  2. <U>WHEN</U> the **customer** selects a **category**, <U>THEN</U> the **menus in the category** page opens, which contains:
      1. **photo**
      2. **name**
      3. **price**
      4. **other characteristics**(e.g. spiciness, manager's recommendations, etc)  
  3. <U>WHEN</U> the customer  selects one of the **menus**, <U>THEN</U> a popup opens to specify the order.
* Exceptional Case: <U>WHEN</U> http request fails to bring **categories** or **menus**, <U>THEN</U> open an alert window.
* Acceptance test:  
```
Feature: Select food
    As a customer
    I want to see food categories and select foods I want to order 

Scenario:
    When the customer selects a category
    Then the menus in the category page opens
    And every menu contains photo
    And every menu contains name
    And every menu contains price
    And every menu contains other characteristics(e.g. spiciness, manager's recommendations, etc)

Scenario:
    Given the customer already selected a category
    When the customer selects one of the menus in the category
    Then a popup opens to specify the order.
```

### Feature 2
* Title: Specify order
* Actors: Customer
* Scenario: 
  1. The **specify order** popup contains:
     1. **select-quantity** buttons: Click **+** or **-** to adjust quantities
     2. **select-options** buttons: <U>WHEN</U> the customer clicks this button, <U>THEN</U> **select options** popup opens(Feature 3).
     3. **total price**
     4. **add-into-my-cart** button
     5. **buy-now** button
  2. <U>WHEN</U> the **customer** adds the current product into **my-cart**, <U>THEN</U> it will be registered into **my-cart**.
  3. <U>WHEN</U> the **customer** clicks **add-into-my-cart**, <U>THEN</U> the **select order** page opens(Feature 1).
  4. <U>WHEN</U> the **customer** clicks **buy-now**, <U>THEN</U> the **my-cart** page opens(Feature 4).
* Exceptional Case:
  1. <U>WHEN</U> http request faild to bring **menu** information, <U>THEN</U> an alert window and **select order"" page opens.
  2. <U>WHEN</U> the customer clicks **+**/**-** button when the quantity is already at its maximum/minimum capacity, <U>THEN</U> nothing should happen.

* Acceptance test: 
```
Feature: Specify order
    As a customer
    I want to specify an order

Background:
    Given the customer just selected a food and popup popped out
    And the food price was 1000
    And the food name was "Cheese Burger"

Scenario:
    When the customer sees the specify order popup at first
    Then there is a picture of "Cheese Burger" at the top
    And there is name text "Cheese Burger" below the picture
    And there is unit price text 1000 below the name text
    And there are select-quantity buttons(+, -) next to the unit price text
    And there is add-into-my-cart button
    And there is buy-now button

Scenario:
    Given the food quantity was 1
    When the customer clicks + button in select-quantity button group
    Then the food quantity turns to 2
    And total price turns to 2000

Scenario:
    Given the food quantity was 100
    When the customer clicks + button in select-quantity button group
    Then the food quantity remains 100

Scenario:
    Given the food quantity was 2
    And the food price was 1000
    When the customer clicks - button in select-quantity button group
    Then the food quantity turns to 1
    And total price turns to 1000

Scenario:
    Given the food quantity was 1
    When the customer clicks - button in select-quantity button group
    Then the food quantity remains 1

Scenario:
    When the customer clicks select-options button
    Then select options popup opens

Scenario:
    When the customer adds the current product into my-cart
    Then the current product is registered into my-cart

Scenario:
    When the customer clicks my-cart button on the popup
    Then the my-cart page opens

Scenario:
    When the customer clicks buy-now button on the popup
    Then the payment page opens
```

### Feature 3
* Title: Select options
* Actors: Customer
* Scenario: 
   1. **Select options** popup contains:
      1. a list of possible options
      2. **select quantity** buttons: + and - buttons on the right side of each entry
      3. **option price**: total price of the selected options
      4. **confirm** and **cancel** button
   2. <U>WHEN</U> the customer clicks confirm button, <U>THEN</U> he/she goes back to the **specify order** page(Feature 2), with the option price added to the total price.
* Exceptional Case: 
   1. <U>WHEN</U> the customer clicks **+** button when the option's quantity is at its maximum capacity, <U>THEN</U> nothing should happen. 
   2. <U>WHEN</U> the customer clicks **-** button when the option's quantity is 0, <U>THEN</U> nothing should happen. 
* Acceptance test: 
```
Feature: Select options
    As a customer
    I want to add some details or options on food in my order


Background:
    Given the customer just clicked select-option button in specify order page for "Cheese Burger"
    And "Cheese Burger" has an option: "tomato slices" with price 500

Scenario:
    When the customer sees the select options popup at first
    Then there is option price text "1000"
    And there is option text "tomato slices"

Scenario:
    Given option quantity of "tomato slices" is 0
    When the customer press + option quantity button of "tomato slices" button
    Then the option quantity turns to 1
    And the total option price turns to 500

    Given option quantity of "tomato slices" is 5
    And the maximum capacity of "tomato slices" is 5
    When the customer press + option quantity button of "tomato slices" 
    Then the option quantity remains 5

Scenario:
    Given option quantity of "tomato slices" is 1
    When the customer press - option quantity button of "tomato slices" 
    Then the option quantity turns to 0
    And the total option price turns to 0

    Given option quantity of "tomato slices" is 1
    When the customer press - option quantity button of "tomato slices" 
    Then the option quantity remains 0

Scenario:
    Given option quantity of "tomato slices" is 1
    When the customer clicks confirm button
    Then the customer goes back to the specify order page
    And the option price 500 is added to the total price in the specify order page.
    And the option description text contains "tomato slices"
```

### Feature 4
* Title: My-cart
* Actors: Customer
* Scenario: 
  1. **My-cart** page contains:
     1. **erase-product** buttons
     2. **revise-quantity** buttons: **+** and **-**
     3. **revise-options** buttons: back to Feature 3
     4. **total price**
     4. **confirm-payment** button
  2. <U>WHEN</U> the **customer** revises **options** and **quantities**, <U>THEN</U> the **total price** will be updated responsively.
  3. <U>WHEN</U> the **customer** clicks **confirm-payment** button, <U>THEN</U> the payment page(Feature 5) opens.
* Exceptional Case: 
  1. <U>WHEN</U> the customer clicks **+**/**-** button when the quantity is already at its maximum/minimum number, <U>THEN</U> nothing should happen.
  2. <U>WHEN</U> this page opens when **my-cart** is empty, <U>THEN</U> go back to Feature 1.
* Acceptance test: 
```
Feature: My-cart
    As a customer
    I want to see and finalize the orders I added into my-cart

Background:
    Given the customer clicked see-my-cart button
    Given entry 1 is "Cheese Burger" * 1
    And the price of "Cheese Burger" is 1000
    And the option of "Cheese Burger" is "tomato slice" * 2
    And the price of "tomato slice" is 500
    Given entry 2 is "Chicken Burger" * 2
    And the price of "Chicken Burger" is 1500
    And the option of "Chicken Burger" is empty

Scenario:
    When the customer first opens this page
    Then the subtotal price of "Cheese Burger" is 2000
    And the subtotal price of "Chicken Burger" is 3000
    And the total price is 5000

Scenario:
    When the customer clicks + button on the right side of the quantity of "Chicken Burger"
    Then the quantity of "Chicken Burger" changes from 2 to 3
    And the subtotal price of "Chicken Burger" is 4500
    And the total price is 6500

Scenario:
    Given the "Chicken Burger" quantity was 100
    When the customer clicks + button on the right side of the quantity of "Chicken Burger"
    Then the "Chicken Burger" quantity remains 100

Scenario:
    When the customer clicks - button on the left side of the quantity of "Chicken Burger"
    Then the quantity of "Chicken Burger" changes from 2 to 1
    And the subtotal price of "Chicken Burger" is 1500
    And the total price is 3500

Scenario:
    When the customer clicks adjust-options button of "Cheese Burger"
    Then the select-options popup opens
    And the selected option is "tomato slice"
    And the quantity of "tomato slice" is 2
    And the option price is 1000

Scenario:
    Given the customer clicks adjust-options button of "Cheese Burger"
    When the customer clicks checkbox of "tomato slice"
    Then the selected option is empty
    And the option price is 0

Scenario:
    Given the customer clicks adjust-options button of "Cheese Burger"
    When the customer clicks + button on the right side of the quantity of "tomato slice"
    Then the quantity of "tomato slice" is 3
    And the option price is 1500

Scenario:
    Given the customer clicks adjust-options button of "Cheese Burger"
    When the customer clicks - button on the left side of the quantity of "tomato slice"
    Then the quantity of "tomato slice" is 1
    And the option price is 500

Scenario:
    Given the "Cheese Burger" quantity was 1
    When the customer clicks - button on the right side of the quantity of "Chicken Burger"
    Then the "Chicken Burger" quantity remains 1

Scenario:
    Given the customer clicks adjust-options button of "Cheese Burger"
    And the customer clicks - button on the left side of the quantity of "tomato slice"
    When the customer clicks confirm button
    Then the select-options popup closes
    And the subtotal price of "Cheese Burger" is 1500
    And the total price is 4500

Scenario
    Given the customer clicks adjust-options button of "Cheese Burger"
    And the customer clicks - button on the left side of the quantity of "tomato slice"
    When the customer clicks back button
    Then the select-options popup closes
    And the total price is 5000

Scenario
    When the customer clicks confirm-payment button
    Then payment page opens
```

### Feature 5
* Title: Payment
* Actors: Customer
* Scenario: 
  1. There are 3 possible ways to pay:
     1. Use credit card: an animation of a credit card reader; the customer inserts a credit card; payment confirmed;
     2. Use online payment: confirm payment using an ISP page;
     3. Pay cash to **clerk**: just confirm;
  2. <U>WHEN</U> the payment is finished, <U>THEN</U> the **customer** gets the **receipt** and his/her **waiting number** <U>AND</U> the the order will be notified to the clerk in the **manage orders** page(Feature 6).
  3. <U>WHEN</U> the **customer** finally clicks the **finish** button, <U>THEN</U> initial page(Feature 1) opens <U>AND</U> my-cart becomes empty if necessary.
* Exceptional case: <U>WHEN</U> some exception happens during the payment procedure, <U>THEN</U> cancel payments and open **my cart** page.
* Acceptance test: 
```
Feature: Payment
    As a customer
    I want to make payment for what I ordered

Background:
    Given the customer clicked confirm-payment button
    And this page opened
    And my-cart contains products of total price 5000
    And the customer's account balance is 10000

Scenario:
    When the customer opens this page
    Then 3 payment options(credit card, ISP, cash) appears

Scenario Outline: make payment
    Given the customer chose <pay option> in this page
    And a payment guide of the chosen option appeared
    When the customer <makes payment>
    Then the account balance should be 5000
    And the payment is finished
    Examples:
        |  pay option   |  makes payment
        |  credit card  |  inserts the customer's credit card into reader
        |  ISP          |  uses customer's smartphone to make payment
        |  cash         |  hands 5000 to a clerk and the clerk confirms payment
    
Scenario:
    When the payment is finished
    Then the customer gets the receipt with order number
    And the clerk is notified in the manage orders page
    And the payment-finish button appears
 

Scenario:
    When any exception happens in the payment page
    Then my-cart page opens with message

Scenario:
    When the customer clicks payment-finish button
    Then the initial page appears
    And my-cart is cleaned up
```


### Feature 6
* Title: Manage orders
* Actors: Clerk 
* Scenario: 
  1. <U>WHEN</U> the **customer** is finished with payment, <U>THEN</U> the **receipt** for the **customer** will be added in the **TODO area** of the **clerk**.
  2. <U>WHEN</U> the **clerk** touches the **receipt**, <U>THEN</U> it will turn into the **Doing** state with a visual change (e.g. color alteration)
  3. <U>WHEN</U> the food is ready and the **clerk** drags the **receipt** to the **DONE area** (with reconfirmation), <U>THEN</U> the **customer** will be notified by the **pending-orders display** and **TTS voice**
     1. Main case: the **customer** responds
     2. Sub case: if the **customer** does not respond, the **clerk** will re-click the **receipt** in the **DONE are** to notify again.
  4. The **customer** receives his/her food.
  5. <U>WHEN</U> the **clerk** drags the **receipt** from the **DONE area** to the **TRASH area** (with reconfirmation), <U>THEN</U> the **receipt** will get out of the clerk's sight.
* Acceptance test:
```
Feature: Manage orders
    As a clerk
    I want to manage orders from customers (change status, inform customers, delete)

Scenario: 
    When a customer finishes payment of an order
    Then an receipt of the order appears in TODO area
    And every receipt contains order number
    And every receipt contains name
    And every receipt contains detailed options

Scenario:
    Given the receipt is placed in TODO area
    When a clerk clicks the receipt
    Then the receipt turns into Doing status with a visual change

Scenario:
    Given the receipt of Doing status is placed in TODO area
    When the clerk clicks the receipt
    Then the receipt turns back to TODO status with a visual change

Scenario:
    Given the receipt of Doing status is placed in TODO area
    And the food is ready
    When the clerk drags the receipt to the DONE area
    Then a reconfirmation popup appears

Scenario Outline: confirm moving to DONE
    Given the clerk dragged the receipt from the TODO area to the DONE area
    And the reconfirmation popup appeared
    When the clerk chooses <yes or no>
    Then the receipt <moves to area>
    Example:
        |  yes or no  |  moves to area
        |  yes        |  moves to DONE area
        |  no         |  stays in TODO area

Scenario:
    When the clerk moved the receipt to DONE area with reconfirmation
    Then a notice appears in pending-orders display and blinks a few times
    And TTS voice informs the customer about the completed order

Scenario:
    Given the receipt is in the DONE area
    And the notice appeared in pending-orders display and TTS
    When the clerk clicks the receipt in DONE area
    Then the notice in pending-orders display blinks again
    And TTS voice informs the same information

Scenario:
    Given the receipt is in the DONE area
    When the clerk drags the receipt to the TRASH area
    Then a reconfirmation popup appears

Scenario Outline: confirm moving to TRASH
    Given the clerk dragged the receipt from the DONE area to the TRASH area
    And the reconfirmation popup appeared
    When the clerk chooses <yes or no>
    Then the receipt <moves to area>
    Example:
        |  yes or no  |  moves to area
        |  yes        |  disappears
        |  no         |  stays in DONE area
```

***
## Iteration Plan
  We will implement feature 1 to 6 at sprint 2.
Each team members will take about 2 features and make components, services, django models to implement the features.

For further sprints, we will add additional features to expand user stories like:
- user using KiWi order with their mobile device (User Login, Store select based on location)
- manager checking status of their menu, editing and adding menus with interfaces given
We will implement these features from sprint 3 one by one and make sure each features working at the end ot the sprint.

***

## User Interface Requirements
### Customer Interface
![](https://1.bp.blogspot.com/-_DFmMOgGCak/W7ml75Kf0ZI/AAAAAAAAAm0/eWcG3dvksdo_3MGl5LgDD-dW5zP0iCbEQCLcBGAs/s1600/Frontend%2Bcunstomer%2Bpages.png)
### Clerk Interface
![](https://3.bp.blogspot.com/-Jxp8yTdf_us/W7o9HTxxTdI/AAAAAAAAAnM/5KXz-bCeam4X6vKf207vZSbqFrgnX-dDACLcBGAs/s1600/page%2B6.png)
### Pending-orders Display
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/e2d421f3-a652-4d9f-9336-8048e848b3f3/page7.png?AWSAccessKeyId=AKIAJLJXUMP5IHUZAPFQ&Expires=1538758494&Signature=MgHjt4dVSkkQHom%2FNt42bq0tdck%3D)
## Revision History
* Rev. 1.00. 2018-10-05
   * initial version
* Rev. 1.01. 2018-10-06
   * separated **specify order** page and **select options** page
   * applied "<U>WHEN</U>-<U>THEN</U>" format more strictly
   * described transitions between feature pages more explicitly
   * un-bolded some unnecessary words (e.g. "page", "button", etc.)
* Rev. 1.02. 2018-10-08
  * added acceptance tests for the features using Gherkin
  * substituted Customer UI interface image
* Rev. 2.00. 2018-10-21
  * added exceptional cases and handligs
  * added iteration plan