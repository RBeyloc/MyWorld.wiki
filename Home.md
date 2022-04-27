# Welcome to the Project Library wiki!

## Draft

### Project goals

The goal of this project is to develope a Java SE desktop app, by console user interface, to assist library personel to manage the book/Media content lending operations, as well as users and content items storing in a DB system. The app is going to be limited to a simple first stage, as professional developement practice aproach, but must be developed using MVC architecture to ensure scalability.    

### Scrum roles

**Product Owner**

**Scrum Master**

**Development Team Members**

### Meeting rules

* 
* 
* 
* 
* 

## Mockup

### Main Menu

The aproach to library personnel work will be divided in three main categories (domains): 

1. Management of users
2. Management of content items (books, media supports)
3. Lending services

This means that the interface offered to the app user will show a first option menu enabling user to select what kind of operation ( related to wich domain) wants to execute. Depending on the option selected from the main menu by the user a secondary menu will be shown in order to restrict operations offered to the domain of operations desired. 

### Detailed Operations

* Management of users

Users of a library are usually created with full personal attributes defined but eventually some of them would require an update; rarelly a library user is going to be deleted from the DB; this only happens if an huge error was done when a new user is declared. But there is an attribute of status that currently would require changes. The status of a user could be described as "lending enabled", "lending disabled or temporary banned" or "deceased". Anyway a Library must keep a users DB that offers library personel to search easily users to manage this entities.

So, users management will require some especific operations that are going to be enumerated and updated if proceed:

1. Create a new user with all data
2. Update user status by libraryId
3. Delete wrong user created by libraryId
4. Update user wrong data (do be detailed furthermore)
5. Get user details and status by libraryId
6. Get user/s list data by name + surname
7. Get list of all users
8. Get list of temporary banned users      

* Management of content items

Items in a library could be of different nature: books, CD, DVD, etc. This items  

1. Create a new item with all data
2. 

* Lending services

## UML Class Diagrams

### MVC engine diagram 

This diagram shows the initial concept of the MVC engine that is going to be used; it is a mockup o btained from another project and will be further evolved to match the Library Project domain. 

![MVC - UML Diagram v 0.0](https://github.com/RBeyloc/MyWorld/blob/master/MyWorld/documentationImages/MVC%20UML%20Class%20Diagram.png)



### Entity classes diagram

