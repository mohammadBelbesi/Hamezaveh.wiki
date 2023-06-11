Welcome to the productsStore wiki! Hamezaveh 
# introduction to our project
## A brief description of the association
The Hamezaveh is a sustainable consumer collective in Jerusalem.
Every month They organise an event to Buy legumes by weight without polluting packaging, at cheap prices and in a good atmosphere.
## The purpose of the project 
In the event the staff spend a lot of time and energy dealing with the customer money transaction and order, that causes the event to feel unorganised and hard to manage. Therefore they are reaching to us to develop a technological (by website) solution  that will solve their problems.
## Requirements 

### Functional requirements
1.	The customer shall be able to login.
2.	The customer shall be able to add to cart.
3.	The customer shall be able to confirm order.
4.	The staff shall be able to add event.
5.	The staff shall be able to add product.

### Non functional requirements
1.	The website shall be available 24/7.
2.	The website should load under 5 seconds.
3.	The ability to move between sections of the website with 5 clicks at most.

## System Design Specifications (SDS)
![uml](https://user-images.githubusercontent.com/127425269/230710577-8bc0f41d-af34-4199-ae48-11b11b8d7059.png)

### Use Case Templets
 
| Name | Login|
| --- | --- |
| Brief Description | The actor logs in to his account |
| Actors | Staff member, User |
| Preconditions | The actor already has an account |
| Basic Flow | **1.** The actor chooses to log in to his account <br> **2.** The actor enters his username and password <br> **3.** The system validates the username and password<br> **4.** The system enables the user to enter his account <br>**5.** The actor enters his account |
| Exception Flow | **3a.** The actor enters an incorrect username or password <br> -The system informs the actor and doesn’t allow the actor to proceed |
| Postcondition | The actor enters his account | 


| Name | Add Event |
| --- | --- |
| Brief Description | the actor adds an event |
| Actors | Staff member |
| Preconditions | The actor has an account |
| Basic Flow | **1.** The actor logs into the system<br>**2.** The system authenticates the user and starts a session<br>**3.** The actor chooses to add an event<br>**4.** The actor is guided by the system to fill in required information to add an event<br>**5.** The system acknowledges that event added<br>**6.** The use case ends |
| Exception Flow | **1a.** The system fails to authenticate the user <br>-The system informs the actor and doesn’t allow the actor to proceed <br>**3a.** The system fails to add an event<br> -The system informs the actor |
| Postcondition | The new event is added |  


| Name | Add To Cart |
| --- | --- |
| Brief Description | the customer adds a product to his shopping cart |
| Actors | Customer |
| Preconditions | The actor has an account |
| Basic Flow | **1.** The actor logs into the system<br>**2.** The system authenticates the user and starts a session<br>**3.** The actor chooses to add a product to his shopping cart<br>**4.** The system acknowledges that the product is added to the cart <br>**5.** The use case ends |
| Exception Flow | **1a.** The system fails to authenticate the user<br> The system informs the actor and doesn’t allow the actor to proceed |
| Postcondition | The product is added to the actor’s shopping cart |  
## Risk Assessments
| # | Risk Type | Risk | Severity (1-3) | Probability (1-3) | Response / Prevention program |
|---|-----------|------|----------------|--------------------|------------------------------|
| 1 | Technical | Website downtime | 3 | 2 | Implement a backup system, regular maintenance and monitoring of the website, and establish a contingency plan |
| 2 | Financial | Payment processing transport| 2 | 3 | Implement a secure payment gateway, perform regular testing, and provide customer support to address any payment issues; in our website we will provide only a link for this feature |
| 3 | Operational | Difficulty managing product inventory | 2 | 2 | Implement an inventory management system, conduct regular stock checks, and establish a process for restocking products |
| 4 | Resource | Insufficient staffing for development and maintenance | 3 | 1 | Develop a staffing plan, prioritize tasks to ensure efficient use of resources, and consider outsourcing or hiring additional staff if necessary |
| 5 | System Compatibility | Incompatibility with Browsers or Devices | 2 | 2 | Implement responsive design for optimal user experience |
| 6 | Data Breach | integration between all pages | 3 | 2 | implement right way of merging each part of the appleaction |



