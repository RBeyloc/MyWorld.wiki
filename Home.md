# Welcome to the Project Library wiki!

## Draft

### Project goals

_The goal of this project is to develope a Java SE desktop app, by console user interface, to assist library personel to manage the book/Media content lending operations, as well as users and content items storing in a DB system. The app is going to be limited to a simple first stage, as professional developement practice aproach, but must be developed using MVC architecture to ensure scalability._  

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

_The aproach to library personnel work will be divided in three main categories (domains):_

**1. Management of users**

**2. Management of content items (books, media supports)**

**3. Lending services**


_This means that the interface offered to the app user will show a first option menu enabling user to select what kind of operation ( related to wich domain) wants to execute. Depending on the option selected from the main menu by the user a secondary menu will be shown in order to restrict operations offered to the domain of operations desired._

### Detailed Operations

* Management of users

_Users of a library are usually created with full personal attributes defined but eventually some of them would require an update; rarelly a library user is going to be deleted from the DB; this only happens if an huge error was done when a new user is declared. But there is an attribute of status that currently would require changes. The status of a user could be described as "lending enabled", "lending disabled or temporary banned" or "deceased". Anyway a Library must keep a users DB that offers library personel to search easily users to manage this entities._

_So, users management will require some especific operations that are going to be enumerated and updated if proceed:_

**1. Create a new user with all data**

**2. Update user status by libraryId**

**3. Delete wrong user created by libraryId**

**4. Update user wrong data (do be detailed furthermore)**

**5. Get user details and status by libraryId**

**6. Get user/s list data by name + surname**

**7. Get list of all users**

**8. Get list of temporary banned users  **    

* Management of content items

_Items in a library could be of different nature: books, CD, DVD, etc. This items could de lended to an user for a periode if their status is avaliable. We must consider that many items of the same "edition" could be added to de library items database (each with a unique libraryId); if we have an an item of an edition and we want to add a new item of the same kind we probably want to copy the basic data of the existing one to create the new one. Anyway we need operations to change availability of an item (available, unanvailable, lost). We need an operation to delete a wrong introduced item. Eventually operations to modify a register. Last, but not least, operations to search items by title, author, libraryId and results filtered by availability._

**1. Create a new item with all data**

**2. Create an item copiing data from another one (by libraryId)**

**3. Get item data by libraryId**

**4. Get list of items data by author**

**5. Get list of items data by title**

**6. Get available items data by author**

**7. Get available items data by title**

**8. Get all items data**

**9. Get all different items data**

**10. Get all items data with lost status**

* Lending services

_This domain is where especific operations associated to lending services of an item to a user will be described. In a basic way a lending ever involves an item and a user; it means some options related to items or users will be offered again in this menu (but not inmplemented twice). We will list all operations but signalling with a (*) symbol the ones mentioned yet._

**1. Get item data by libraryId(*)**


## UML Class Diagrams

### MVC engine diagram 

_This diagram shows the initial concept of the MVC engine that is going to be used; it is a mockup o btained from another project and will be further evolved to match the Library Project domain._

![MVC - UML Diagram v 0.0](https://github.com/RBeyloc/MyWorld/blob/master/MyWorld/documentationImages/MVC%20UML%20Class%20Diagram.png)



### Entity classes diagram

