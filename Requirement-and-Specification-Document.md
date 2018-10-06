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
* Acceptance test: 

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
  3. <U>WHEN</U> the **customer** clicks **my-cart button**, <U>THEN</U> the **my-cart** page opens(Feature 4).
* Acceptance test: 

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
* Acceptance test: 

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
* Acceptance test: 

### Feature 5
* Title: Payment
* Actors: Customer
* Scenario: 
  1. There are 3 possible ways to pay:
     1. Use credit card: an animation of a credit card reader; the customer inserts a credit card; payment confirmed;
     2. Use online payment: confirm payment using an ISP page;
     3. Pay cash to **clerk**: just confirm;
  2. <U>WHEN</U> the payment is finished, <U>THEN</U> the **customer** gets the **receipt** and his/her **waiting number**.
  3. <U>WHEN</U> the **customer** finally clicks the **finish** button, <U>THEN</U> the **clerk** will be notified in the **manage orders** page(Feature 6).
* Acceptance test: 

### Feature 6
* Title: Manage orders
* Actors: Clerk 
* Scenario: 
  1. <U>WHEN</U> the **customer** is finished with payment, <U>THEN</U> the **receipt** for the **customer** will be added in the **TODO area** of the **clerk**.
  2. <U>WHEN</U> the **clerk** touches the **receipt**, <U>THEN</U> it will turn into the **Doing** state with a visual change (e.g. color alteration)
  3. <U>WHEN</U> the food is ready and the **clerk** drags the **receipt** to the **Done field** (with reconfirmation), <U>THEN</U> the **customer** will be notified by the **pending-orders display** and **TTS voice**
     1. Main case: the **customer** responds
     2. Sub case: if the **customer** does not respond, the **clerk** will re-click the **receipt** in the **Done field** to notify again.
  4. The **customer** receives his/her food.
  5. <U>WHEN</U> the **clerk** drags the **receipt** from the **Done field** to the **Trash field** (with reconfirmation), <U>THEN</U> the **receipt** will get out of the clerk's sight.
* Acceptance test:

## User Interface Requirements
### Customer Interface
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/38fe8b5a-75b0-4b20-b318-d815cac853ad/Untitled.png?AWSAccessKeyId=AKIAJLJXUMP5IHUZAPFQ&Expires=1538758409&Signature=7o37JEfIBcuTZ1ft6zS7I7Qyoyw%3D)
### Clerk Interface
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/8bc7fc00-bcec-4fef-bcf3-95f35bea4dbf/page6.png?AWSAccessKeyId=AKIAJLJXUMP5IHUZAPFQ&Expires=1538758464&Signature=uRHgq%2BXboeVxiTno8wWgn9CfF1w%3D)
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