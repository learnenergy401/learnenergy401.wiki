https://docs.google.com/a/ualberta.ca/document/d/1AWHVUshDM9ACD9GusYXnIT2YjdnCvtvpnsj5Lm6Crao/edit?usp=sharing

# Software Design Document

Our project is a web based project and will follow a service oriented architecture. The project will follow RESTful API calls as this project is primarily a web based project and REST is commonly used for web development. Our project will be a site which contains a list of courses were users, mainly purchasers and vendors can access and post courses to gather interest among the rest of the community.

##Component Diagram
![](https://github.com/learnenergy401/learnenergy401/blob/master/Document%20Images/Component%20Diagram.png)

##Entity-Relationship Diagram

![](https://github.com/learnenergy401/learnenergy401/blob/master/Document%20Images/ER%20diagram.png?raw=true)

Here we have our classes defined as our entities and and we have our relationships between them. 

Our main class here is our **user class** which is every person with an account. It has a relation with the **Role class** which mainly contains an integer value indicating what kind of account it is. For example, a one would indicate it is a server admin, two is a purchaser and three is a vendor. Our user has a primary key which is it’s ID. 

Our user is also connected to another class which is called **user courses**. This class consists of a list of course ids, user ids and request ids. This allows us to keep track of what courses our user has expressed interest in or has proposed to. Users are also in relation to the **notification class** as users may need to be notified for various reasons while using the site.

The **course class** is mainly comprised of a list of courses and can have tags which allow users to be able to search and find the course more easily. Courses will contain its own ID which is its primary key and also the user’s id to know who has created the course. 

Our **request class** is mainly a class which keeps contains what type of request it is. As of right now it is just expression of interest or a proposal for a course. It is also in relation to a **form class** which will provide form provided that there is a proposal. 

The **signUpList class** is a class where users will sign up by filling the proper forms (email and password and other details) and it will then notify admins. If the admins accept then those users will be successfully added to our website as a valid user. 

Our data is stored within firebase and we will be using the firebase database calls to store and call information from the database. Firebase database is stored in a tree like structure which allows us to create multiple classes within the tree and branch off to contain details about a class. 

##Class Diagrams

![](https://github.com/learnenergy401/learnenergy401/blob/master/Document%20Images/LearnEnergy%20Class%20Diagrams.png?raw=true)
Here we have our classes and the variables and methods that we will use to call them. 

Just as in our ER diagram, the main class is our user class which contains information about the user and has methods which allow us to grab information about a user. It is in relation to the role class which is an integer which determines what kind of user it is. The relationship that we determined this to be was an one to one relationship as each user can only have one role and they must have a role in order to be a user. Users are also related to the notification class which we determined the relationship to be many to many as many users can have many notifications. This is mainly because users may be notified on different things. 

User courses is a class which gathers all the ids from user, courses and requests and put its into a list. This is needed as it allows us to keep track of which user has either expressed interest in a course or has proposed to a course. Here we have methods which let us get the user course list and from this we can either search through it to find what we need or edit it if say a user decides they want to change their expression of interest into a proposal. 

Course class is a class where it contains a list of courses that vendors have created. Here we can look through the list of courses in order to gather information of a course. It is also in relation to the tag class which is what is used to categorize courses.

SignUpList class is a class that contains a list of users who want to be part of the site. They will fill in their information and then it will notify an admin. The admin then decides to accept or reject the user. If accepted, the user is successfully added onto the site. 

These classes will be created in our firebase database where we will then be able to call them by their unique id's or by the fields that are provided. Firebase when creating a new object into the database will assign an unique key to it which we can use to gather the data. For example, by creating the class "Courses", every time a course is added, firebase will assign it an unique key which will then contain information about that course. Firebase database works in a tree like format for storing its data. 

## Sequence Diagrams

### Admin
![](https://github.com/learnenergy401/learnenergy401/blob/master/Document%2520Images/Sequence%20Diagram%20admin%20CMPUT%20401%20-%20Page%201.png)

In our sequence diagram for the Admin, the user would log and be authenticated by the data base. Once logged in, the admin can receive notifications from other users. If there are notifications that need certain admin approvals or declines the admin can do so.

### Purchaser
![](https://github.com/learnenergy401/learnenergy401/blob/master/Document%2520Images/Sequence%20Diagram%20buyer%20CMPUT%20401%20-%20Page%201.png)

This is the sequence diagram for the buyer/purchaser. The purchaser must login and be authenticated by the database first. Then the purchaser can search for courses in the database and get a list returned to them. After a purchaser finds a course they can send an EOI to the vendor. The vendor then send a proposal back to the purchaser where they can accept or decline the offer. After an accept, finalizations of the proposal can commence.

### Vendor
![](https://github.com/learnenergy401/learnenergy401/blob/master/Document%2520Images/Sequence%20Diagram%20seller%20CMPUT%20401%20-%20Page%201.png)

This is the sequence diagram for the seller/vendor. Like everyone else the vendor must log in and be authenticated by the database before being able to do anything. A vendor can create a course. It can also do transactions between purchasers who are showing EOI and would like to accept the vendor's proposals.