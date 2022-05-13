# Welcome to the Project Library wiki!

## Draft

### Project goals

_The goal of this project is to develope a Java SE desktop app, by console user interface, to assist library personel to manage the book/Media content lending operations, as well as users and content items storing in a DB system. The app is going to be limited to a simple first stage, as professional developement practice aproach, but must be developed using MVC architecture to ensure scalability._  

### Scrum roles

**Product Owner:**

Albert Yarza


**Scrum Master**


**Development Team Members**

Giselle Montero

Àlex M. Sanguino

Ricard Beyloc


### Meeting rules

* 
* 
* 
* 
* 
# Versions 

 [Trello Link ](https://trello.com/b/09PuRkEg/library-project)

## v0.1  
**Goal**    
From a very basic three-classes project we transform this releas into an MVC pattern with packages, domains, and tests.  

**Description**  
MyWorld is a console application that manages the main 3 operations for a library:  
* Create a new user  
* Create a new item  
* Create a new lending  

## v0.2  
**Goal**    
We will see a list of the DDBB of each class.

**Description**  

[v.0.2.1](https://github.com/RBeyloc/MyWorld/releases/tag/v.0.2.1)

## v0.3  
**Goal**    
Add some differents options to each class

**Description**  
We will implement three next functionalities in this verison:  
* Update a user  
* Update an item  
* Returning a book previously borrowed 

## v0.4   
**Goal**     
Improve the lending security.   

**Description**   
For now, the lending system is not doing any check. From now on, everytime we create a new Lending, we will check if the user has any penalty and if the item is available.  

## v1.0   
**Goal**     
An app for librarians which help to manage differents items, users and lendings.   

**Description**   
The applicacion will have different 3 different classes User, Ejemplar and Lending.  
The user will be able to do different things from the 3 diferent clases:  

**From user:**  
* Create a new user  
* List all users  
* Update user information (name, surname, birthdate, adress, email, phoneNumber, status)   
* See all user information searching by their idNumber.    

**From item:**  
* Create a new item  
* List all items  
* Update item information (title, author)  
* List only items available  
* Delete an item  

**From Lending:**  
* Create a new lending  
* List all lendings
* List overdue lendings
* Return a lending.



# Mockups

[Mockup v 0.1](https://github.com/RBeyloc/MyWorld/wiki/Mockup-v-0.1)


# UML Class Diagrams

### MVC engine diagram 

_This diagram shows the initial concept of the MVC engine that is going to be used; it is a mockup o btained from another project and will be further evolved to match the Library Project domain._

![MVC - UML Diagram v 0.0](https://github.com/RBeyloc/MyWorld/blob/master/MyWorld/documentationImages/MVC%20UML%20Class%20Diagram.png)



### Entity classes diagram

![Entities UML Class Diagram](https://github.com/RBeyloc/MyWorld/blob/master/MyWorld/documentationImages/entities_UML.png)