# KiWi Order Requirement and Specification Document
# 05/10/2018 version 1.0 

## Project Abstract
  ***KiWi Order*** is a flexible automatic ordering system for food stores such as coffee shops or restaurants. By integrating automatic kiosk and remote ordering service(e.g. using smart phones), ***KiWi Order*** will provide store managers with an easier, accessible solution for managing both customers who order at the store and those who order with their smart phones.

## Customer
  In general, any kind of food store managers can be our potential customers. More specifically, our main target customers will be managers of food store with high ordering traffics(e.g. low-priced coffee shops, college cafeterias, etc.)

## Competitive Landscape 
  Our main competitor is *CI Tech*, the manufacturer of the currently dominant unmanned kiosk products for food stores. We expect ***KiWi Order*** to be more competitive with respect to the following:
### 1. Price  
  Instead of machines which cost about $3,000 each, an iPad is decent enough for servicing ***KiWi Order***, costing only about $500(latest model of iPad 9.7). Moreover, the software updates will be 100% free, since ***KiWi Order*** is SaaS.
### 2. Flexibility  
  Unlike the existing kiosk systems which only provides kiosk service, ***KiWi Order*** also provides remote ordering service in a single system. With ***KiWi Order***, managers will no more have to worry about integrating the two.

## User Stories
### Feature 1
* Title: Select food
* Actors: Customer
* Scenario  
  1. An **iPad** is initially displaying food **categories**(e.g. hamburgers, beverages, snacks, etc.).  
  2. The **customer** selects a **category**.  
  3. The iPad displays the specific **menus** in the **category**. The **menu** contains **photo**, **name**, **price**, and **other characteristics**(e.g. spiciness, manager's recommendations, etc)  
  4. User selects one of the **menus**.  
  5. A popup window for selecting **options**.
* Acceptance test: 

### Feature 2
* Title: Select options
* Actors: Customer
* Scenario: 
  1. The **select-option** popup window contains:
     1. **select-quantity buttons**
     2. **select-option buttons**(e.gs,. additional cheese?)
     3. **total price**
     4. an **add-into-my-cart button**
     5. a **buy-now button**
  2. The **customer** adds the current product into **my-cart**.
  3. The **customer** clicks **my-cart button** and moves to the **my-cart** page.
* Acceptance test: 

### Feature 3
* Title: My-cart
* Actors: Customer
* Scenario: 
  1. **My-cart** page contains:
     1. **erase-product buttons**
     2. **revise-quantity buttons**
     3. **revise-options buttons**
     4. a **confirm-pay button**.
  2. The **customer** revises **options** and **quantities**.
  3. The **customer** clicks **confirm-pay button**.
* Acceptance test: 

### Feature 4
* Title: Payment
* Actors: Customer
* Scenario: 
  1. There are 3 possible ways to pay:
     1. Use credit card: an animation of a credit card reader; the customer inserts a credit card; payment confirmed;
     2. Use online payment: confirm payment using an ISP page;
     3. Pay cash to **clerk**: just confirm;
  2. The **customer** gets the **receipt** and his/her **waiting number**.
  3. The **customer** clicks the **finish button**.
* Acceptance test: 

### Feature 5
* Title: Manage orders
* Actors: Clerk 
* Scenario: 
  1. When the **customer** is finished with payment, the **receipt** for the **customer** will be added in the **TODO area** of the **clerk**.
  2. When the **clerk** touches the **receipt**, it will turn into the **Doing** state with a visual change (e.g. color alteration)
  3. When the food is ready and the **clerk** drags the **receipt** to the **Done field** (with reconfirmation), the **customer** will be notified by the **pending-orders display** and **TTS voice**
     1. Main case: the **customer** responds
     2. Sub case: if the **customer** does not respond, the **clerk** will re-click the **receipt** in the **Done field** to notify again.
  4. The **customer** receives his/her food.
  5. The **clerk** drags the **receipt** from the **Done field** to the **Trash field** (with reconfirmation)

## User Interface Requirements
### Customer Interface
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/38fe8b5a-75b0-4b20-b318-d815cac853ad/Untitled.png?AWSAccessKeyId=AKIAJLJXUMP5IHUZAPFQ&Expires=1538758409&Signature=7o37JEfIBcuTZ1ft6zS7I7Qyoyw%3D)
### Clerk Interface
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/8bc7fc00-bcec-4fef-bcf3-95f35bea4dbf/page6.png?AWSAccessKeyId=AKIAJLJXUMP5IHUZAPFQ&Expires=1538758464&Signature=uRHgq%2BXboeVxiTno8wWgn9CfF1w%3D)
### Pending-orders Display
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/e2d421f3-a652-4d9f-9336-8048e848b3f3/page7.png?AWSAccessKeyId=AKIAJLJXUMP5IHUZAPFQ&Expires=1538758494&Signature=MgHjt4dVSkkQHom%2FNt42bq0tdck%3D)
## Revision History
Rev. 1.0. 2018-10-05 - initial version