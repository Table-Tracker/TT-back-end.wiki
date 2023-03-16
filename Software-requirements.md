
# Software requirements <br /> specifications <br /> for <br /> TableTracker

### Prepared by BGgeeks March 12, 2023



# **1. Introduction**


##  **1.1** Purpose
The purpose of this document is to present a detailed description of the TableTracker system. This document will explain how the system should behave, its purpose, features and constraints. This document is intended for the developers of the system and people who want to know about it.


##  **1.2** Project description
The purpose of this web application is to help people plan their visit to a restaurant or a cafe which suits their wishes best. With our service you can book a table at any place in your town whenever you want. The application lets you know whether the place is crowded or not and what services they currently offer.


##  **1.3** Intended Audience
This application prototype is intended for people of every age who want to plan their visit to a venue or a hotspot simply and efficiently.


# **2. Overall description**


## **2.1** Product features

Main features:

2.1.1 The User can book a table, pick a date, time and number of places being booked.

2.1.2 The User can look up a place, rate it and see the menu.

2.1.3 The Administrator can manage a facility and its personnel.


## **2.2** User classes

There are three types of users in the application. First is a user, a regular application user. Second is a waiter, a person responsible for the acceptance of the orders. Third is an administrator, the establishment administrator. 


## **2.3** Operating environment



* DBMS: My SQL Server.
* Client/server system.
* Operating system: multiplatform.
* Platform: .NET.


## **2.4** Assumptions and dependencies

The server will be developed using C# programming language and client will be developed using javascript. Other dependencies: 



* React.
* Bootstrap.
* MySQLServer.
* Entity Framework.
* OAuth 2.0.
* Docker.


# **3 Requirement specification**


## **3.1** Nonfunctional requirements



1. Compatibility - the application should work on Google Chrome, Firefox, Opera and Safari browsers.
2. Database security should correspond to HIPAA rules.
3. Page markup should allow reaching the settings page within 3 clicks.
4. Email verification is required after signing up.
5. The system must support two-factor authentication.
6. Security - the system must keep user data in a secure database and prevent data leakage outside the system. User passwords are required to include at least 8 characters.
7. Reliability - the system's response to the user's request should be short and not exceed a few seconds. 
8. Usability - the interface should be convenient and understandable for the user.
9. Flexibility - the system should be open to changes and be ready to add new functionality.


## **3.2** Functional requirements


### User

The User can:



1. Register.
2. Log in.
3. Enable two-factor authentication.
4. Book a table while having the ability to choose time, date, seats count and menu.
5. View brief info about the establishment, view menu(if any) and rate the establishment.
6. Search establishments on a map.
7. Filter establishments.
8. Set reminders about a booked table on a particular time.
9. View the history of bookings.
10. Change his profile info (email, name, avatar).
11. Leave a review on the establishment.
12. Add establishments to favourites.
13. View favourites list.
14. View list of currently active bookings.
15. Pay for his order in the application.
16. Chat with some kind of support of the establishment.
17. Change account settings(Security and Privacy, app theme).
18. View suggestions made by the application based on the user's bookings and preferences.
19. Create templates for bookings.
20. Manage existing booking templates.
21. Call the administrator of the establishment (which would use the phone app for the call itself).
22. View the interactive map of the establishment. (choose the table to book there)

### Waiter


The Waiter can do all the things the User can plus:



1. Change the table status.
2. Accept orders.
3. View pending orders.
4. Change his current state.


### Administrator

The Administrator can do all the things the Waiter can plus:



1. Manage the establishments personnel (add, remove personnel).
2. Change the personnel’s current state.
3. View current personnel state.
4. Edit establishment info page.
5. Edit establishment work time.
6. Edit menu.
7. View errors which may occur.
8. Moderate orders.
9. Chat with users.
10. View statistics about his establishment bookings.
11. Edit the establishment map.
12. Manage special propositions of the establishment.


### System

The system should:



1. Notify the user about successful or unsuccessful bookings.
2. Notify the waiters about bookings.
3. Notify the administrators about employee status change.
4. Log all the errors into the file and send it to the administrator.